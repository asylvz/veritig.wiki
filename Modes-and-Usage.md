# Modes and Usage

veritig provides seven modes for different stages of svtig analysis.

## Common Options

| Option | Description | Default |
|--------|-------------|---------|
| `--preset (-P)` | minimap2 preset (e.g., asm5, asm10, asm20) | asm10; asm5 for `--project` / `--verify` |
| `--threads (-T)` | Number of threads for minimap2 | 16 |
| `--min-map-ratio (-M)` | Minimum mapping ratio (`--concordance`, `--validate`, `--filter`, `--compare`, `--verify`) | 0.85 |
| `--min-identity (-I)` | Minimum alignment identity (`--concordance`, `--validate`, `--filter`, `--compare`, `--verify`) | 0.85 |
| `--detailed (-D)` | Write additional analysis files (summary, size bins, SV types) — **`--concordance` and `--validate` only**; other modes ignore it but still create an empty `detailed/` folder | off |
| `--skip-mapping (-m)` | Skip minimap2, use existing PAF files | off |
| `--out (-o)` | Output folder path; all results go into a `veritig_results/` subfolder inside it | `./veritig_results/` |
| `--sample (-s)` | Sample name | sample |

All output filenames below are relative to `<--out>/veritig_results/`. For example, `veritig --stats ... -o output/ -s sample` writes `output/veritig_results/sample.stats.tsv`.

---

## `--stats` — svtig Statistics

Computes descriptive statistics of svtig sequences directly from FASTA files. No assembly or mapping required.

**Use when:** You want a quick overview of your svtig set before running alignment-based analysis.

```bash
# Single set
veritig --stats --svtig1 svtigs.fa -o output/ -s sample_name

# Two sets (e.g., phased svtigs)
veritig --stats --svtig1 svtigs_h1.fa --svtig2 svtigs_h2.fa -o output/ -s sample_name
```

**Output:** `{sample}.stats.tsv` with total count, total bases, min/max/mean/median size, N50, GC content, N content, and size distribution. When two sets are provided, each set is reported separately along with combined statistics.

---

## `--concordance` — Comprehensive per-haplotype QC

Aligns svtigs to haplotype assemblies and reports a separate concordance score for **each (svtig × haplotype) pair**. Use when you want to see how each svtig relates to each assembly individually.

**Algorithm:**
- Each svtig is aligned to H1 and H2 separately
- All alignments (primary + supplementary) of an svtig against a given haplotype are aggregated into a **combined mapping ratio** (Σ aligned bases / svtig length, capped at 1.0)
- Per-svtig metrics computed independently for each haplotype
- An svtig is concordant when both R ≥ τ_R and I ≥ τ_I (defaults 0.85), where I is the mean alignment identity over that svtig's alignment records of type `tp:A:P`
- VeriScore is computed from the combined R, the mean identity, and the mean MAPQ. The mean MAPQ is truncated to a whole number before scoring.
- minimap2 is run with `--secondary=no`. In its PAF output every non-overlapping piece of a split alignment is a record of type `tp:A:P`, and all of these enter R, the mean identity and the mean MAPQ. A record of any other type (in practice the inverted piece of an inversion, `tp:A:I`) adds its aligned bases to R only.

**Output:** One row per (svtig × haplotype) pair that produced an alignment. An svtig that aligns to both haplotypes gets one row per haplotype, so it can be concordant on H1 and discordant on H2. An svtig with **no alignment at all** to one haplotype has **no row** for that haplotype — a missing row means no alignment was found, not a failed threshold. An svtig that aligns to neither haplotype gets a single row with `haplotype=unmapped`. The report does not have exactly (number of svtigs × number of haplotypes) rows.

**Use when:**
- You want detailed per-haplotype quality metrics
- You're validating pre-existing phasing (with `--phase`)
- You need to see asymmetric matches (svtig fits H1 but not H2)

```bash
# Single svtig file, evaluate against both haplotypes
veritig --concordance --h1 hap1.fa --h2 hap2.fa --svtig1 svtigs.fa -o output/ -s sample

# Two pre-phased svtig files (e.g., from `SVarp --phase`)
veritig --concordance --h1 hap1.fa --svtig1 svtigs_h1.fa \
                      --h2 hap2.fa --svtig2 svtigs_h2.fa \
                      --phase -o output/ -s sample
```

The `--phase` flag is for input format only: it tells veritig that two pre-phased svtig files are provided (svtig1 expected from H1, svtig2 from H2). All four (svtig set × haplotype) combinations are evaluated and reported separately. Where the svtig labels and the assemblies' H1/H2 labels are known to correspond, the four rates show how well the input phasing holds. Often the two come from independent phasing and do not correspond. For that case each svtig is also assigned to one haplotype, with the two svtigs of a locus going to different haplotypes. The summary gives the result in the `assigned` rows and the report marks the row of the assigned haplotype (`selected`). See [Output Format](Output-Format).

**Output:**
- `{sample}.svtig.report.tsv` — per (svtig × haplotype) row: combined map ratio, identity, MAPQ, VeriScore, concordant flag, and whether the row is that of the haplotype the svtig is assigned to
- `{sample}.svtig.concordance.tsv` — summary rates per (svtig set × haplotype), then per svtig (`both` and `assigned` rows)

---

## `--validate` — Best-mapping summary QC

Aligns svtigs to haplotype assemblies and reports **only the single best alignment per svtig**. Use when you want a one-line summary per svtig: where did this fit best, and how well?

**Algorithm:**
- Each svtig is aligned to H1 and H2 separately
- Only **primary alignments** are considered (supplementary discarded)
- For each svtig, the best primary alignment wins: the one with the highest mapping ratio and, since v1.2.0, the higher identity when the mapping ratios are equal
- If concordant primaries exist in **both** haplotypes → the svtig is labeled `Homo`
- Otherwise the label is `H1` or `H2` purely by which haplotype gave the higher mapping ratio, with **no quality requirement** — an svtig that is concordant on neither haplotype still gets an `H1` or `H2` label. A tie in mapping ratio goes to the haplotype with the higher identity (since v1.2.0), and to `H1` when the identity is equal too.
- An svtig with no primary alignment in either haplotype is labeled `unmapped`
- VeriScore is computed from the best primary's R, I, and MAPQ

**Output:** Each svtig appears **once** in the report. The haplotype label (H1 / H2 / Homo / unmapped) is a byproduct of the best-mapping selection — it tells you where the best fit was, however poor that fit is. Read the `concordant` column alongside the label: `Homo` is quality-gated, `H1` and `H2` are not.

**Use when:**
- You want a compact one-line-per-svtig summary
- You don't need separate H1/H2 metrics, just the best
- You want to know on which contig of the assembly each svtig's best single alignment lies

```bash
veritig --validate --h1 hap1.fa --h2 hap2.fa --fasta svs.fa -o output/ -s sample
```

**Output:**
- `{sample}.sv.report.tsv` — one row per svtig: target contig, haplotype label (H1/H2/Homo/unmapped), best primary's map ratio, identity, MAPQ, VeriScore
- `{sample}.sv.concordance.tsv` — summary by haplotype

---

## `--filter` — svtig Filtering

Maps svtig sequences to a single haplotype assembly and outputs only those that pass concordance thresholds as a new FASTA file. Supplementary alignments are accumulated when computing the mapping ratio.

A single assembly is sufficient because the goal is quality-based selection rather than haplotype comparison; this also makes the mode applicable when only one haplotype assembly is available.

**Use when:** You want to produce a cleaned svtig set for downstream analysis.

```bash
# Default thresholds (0.85/0.85)
veritig --filter --h1 hap1.fa --svtig1 svtigs.fa -o output/ -s sample_name

# Stricter thresholds
veritig --filter --h1 hap1.fa --svtig1 svtigs.fa -M 0.95 -I 0.95 -o output/ -s sample_name
```

**Output:** `{sample}.filtered.fa` containing only concordant svtigs.

---

## `--compare` — svtig Set Comparison

Compares two svtig sets by mapping both to the same assembly and reporting side-by-side concordance metrics. Supplementary alignments are accumulated.

**Use when:** You want to compare svtigs from different callers, parameter settings, or samples.

```bash
veritig --compare --h1 hap1.fa --svtig1 setA.fa --svtig2 setB.fa -o output/ -s sample_name
```

**Output:** `{sample}.compare.tsv` with per-set metrics: concordance rate, average mapping ratio, average identity, average MAPQ, average svtig size, SV composition, and concordance percentages stratified by size bin (50–100 bp, 100–500 bp, 500 bp–1 kb, 1–10 kb, 10 kb+).

`concordance_rate` and every average in this file are computed over the svtigs that produced a primary alignment (`total_mapped`), not over all input svtigs (`total_input`); the per-size-bin percentages use the mapped count in that bin as the denominator. This is the opposite of `--concordance`, which reports rates over total input and counts unmapped svtigs as discordant. A set can therefore show a higher `concordance_rate` here simply because fewer of its svtigs mapped, so read `concordance_rate` next to the `total_input`, `total_mapped` and `total_unmapped` rows in the same file.

---

## `--project` — Linear projection of svtigs to VCF

An assembly-based SV caller that aligns input contigs (svtigs or any other FASTA) to a linear reference and extracts SV events (INS, DEL, DUP, and candidate INV) into a single-sample VCF. Conceptually similar to PAV or SVIM-asm. Bridges svtig pipelines to VCF-based downstream tools.

**Use when:** You need a VCF representation of the SVs in your svtig set.

**Algorithm:**
- **INS / DEL** — read from the minimap2 `cs` tag of each svtig alignment. INS can also be recovered from query gaps between two split alignments of the same svtig (gap ≥ `--min-split-svlen`, default 2000 bp), but this path is **off by default** since v1.1.0: it accepts pairs whose two flanks are up to `--max-split-distance` apart on the reference, and a pair that skips kilobases of reference is not a simple insertion. Enable it with `--split-ins`. A soft-clip at a single alignment end is never emitted as an INS, because the unaligned part has no anchor on the other side.
- **DUP** — an INS relabeled as DUP when its inserted sequence realigns into the flanking reference window at ≥ `--dup-similarity` identity (default 0.85).
- **INV** — called from three query-consecutive alignments of the same svtig on the same chromosome with a (+,−,+) or (−,+,−) strand pattern. The span is taken from the two flanking alignments only: the inverted middle segment is never checked against that span, there is no upper span cap, the only size test is `--min-svlen`, and no post-call FILTER is applied (the DUP and `Ambig` steps skip non-insertion events, so an INV is always `PASS` unless flagged `Untagged`). Inversion calls from `--project` should be treated as low confidence and confirmed independently, for example with `--verify`.

Input is flexible — provide one FASTA (unphased mode), two FASTAs (phased mode), or three (phased plus SVarp untagged). Phased mode is automatically enabled when both `--svtig1` and `--svtig2` are given (no separate flag). `--svtig3` is read in phased mode only: without `--svtig2` it is silently ignored and no warning is printed.

```bash
# Single FASTA (unphased input → unphased GT)
veritig --project --ref ref.fa --svtig1 svtigs.fa -o output/ -s sample

# Phased input: H1 + H2 merged into one VCF; GT records which input FASTA the
# call came from (1|0 = svtig1 only, 0|1 = svtig2 only, 1|1 = matched in both)
veritig --project --ref ref.fa \
        --svtig1 svtigs_h1.fa --svtig2 svtigs_h2.fa \
        -o output/ -s sample

# Phased + SVarp untagged: untagged svtigs are matched against the H1/H2 calls.
# A match only adds support to the existing call. A novel untagged call is emitted
# as assumed homozygous (GT=1|1) with FILTER=Untagged -- that GT is a placeholder,
# not a measurement. Run --verify to resolve it.
veritig --project --ref ref.fa \
        --svtig1 svtigs_h1.fa --svtig2 svtigs_h2.fa --svtig3 svtigs_untagged.fa \
        -o output/ -s sample
```

The GT written by `--project` records only which input FASTA the call came from, not evidence-based phase: `--project` never reads the haplotype assemblies, and `1|1` means an H1 call and an H2 call fell within the merge tolerances of each other. Use `--verify` for a genotype derived from the assemblies themselves.

**Key options:**

| Option | Description | Default |
|--------|-------------|---------|
| `--ref (-R)` | Linear reference FASTA | — |
| `--svtig3 (-U)` | SVarp untagged (unphased) svtigs FASTA, optional; **requires `--svtig2` — silently ignored in unphased mode** | — |
| `--min-svlen (-L)` | Minimum SV length emitted from the alignment CIGAR (`cs` tag) and for INV | 50 |
| `--min-mapq (-Q)` | Minimum svtig alignment MAPQ; alignments below this are discarded before SV extraction (use `-Q 0` to keep all alignments, including multi-mapping svtigs) | 20 |
| `--split-ins (-S)` | Also call INS from query gaps between split alignments; see the algorithm note above | off |
| `--dup-similarity (-C)` | Identity threshold to reclassify INS as DUP via self-similarity | 0.85 |

`--min-svlen` does not apply to every call path. Insertions from split alignments are off by default (`--split-ins`); when enabled they use a separate threshold, `--min-split-svlen`, default 2000 bp. Unaligned sequence at a single alignment end (a soft-clip) is never called as an insertion.

Twelve further parameters are settable on the command line but not listed in `--help`, because they rarely need changing. Their defaults were chosen on simulation and 1KG ONT data: `--cluster-window` (200), `--cluster-size-ratio` (0.7), `--dedup-pos-tol` (50), `--dedup-size-tol` (0.1), `--min-split-svlen` (2000), `--max-split-distance` (100000), `--dup-window-factor` (2.0), `--ambig-kmer-size` (15), `--ambig-threshold` (5), `--ambig-min-window` (5000), `--merge-pos-tol` (50), `--merge-size-tol` (0.1). Only the DUP minimum size (50 bp) is compiled in and cannot be set.

**Output:** `{sample}.projected.vcf` (plain VCF) with INS, DEL, DUP, and candidate INV records (see the INV note under **Algorithm** above), and `{sample}.projected.bed` listing the same calls in an extended BED-like format (chrom, start, end, svtig_id, svtype, svlen, mapq, haplo, alt_seq). The VCF documents the call source per record (`SVTIG=...` INFO field).

---

## `--verify` — Sequence-level VCF call verification

Tests each VCF SV call for sequence-level fidelity against haplotype-resolved assemblies of the same sample. Reconstructs the expected post-variant sequence and aligns it to each supplied haplotype with a gap-aware acceptance criterion.

Accepts VCFs whose records carry INFO/SVTYPE `INS`, `DEL`, `DUP` or `INV`. This covers `--project` output, PAV and SVIM-asm. `INS` and `DUP` need the inserted sequence in ALT. A `DEL` may give the deleted sequence in REF or be symbolic (`<DEL>`). The length of a record is INFO/SVLEN. Without SVLEN it is END − POS for a `DEL` or `INV`, and when END is missing too it is taken from the alleles if both are sequences (`DEL`: REF − ALT, `INS` and `DUP`: ALT − REF, `INV`: REF − 1). The last two rules are new in v1.2.0. Since v1.1.0 a subtype of `DEL`, `INS` or `DUP` is treated as its parent type (`DUP:TANDEM` as `DUP`, `INS:ME` as `INS`). `INV` is matched exactly, so a subtype of `INV` is not tested. A `BND` record, an `INS` or `DUP` whose ALT is symbolic (`<INS>`, `<DUP>`, `<DUP:TANDEM>`), and a record for which no length can be found are not tested either. They are still written out with `VERIFIED=no`. Since v1.2.0 their `VERIFY_REASON` says why they were not tested (`unsupported_type`, `symbolic_alt`, `no_length`, `no_flank`, `pos_outside_contig`, `contig_not_in_ref` or `too_short`), so they can be told apart from a call that was tested and failed. A VCF in which no record can be tested is written out the same way (v1.1.0 stopped with an error). Only the first ALT of a multi-allelic record is tested.

A record is verified on a haplotype when the reconstructed sequence aligns to that haplotype with map ratio ≥ `--min-map-ratio` (default 0.85) and identity ≥ `--min-identity` (default 0.85) — the same two options the concordance modes use — and the largest insertion gap, the largest deletion gap and the target-vs-query span difference are all below max(`--min-indel-gap`, SVLEN × `--gap-frac`), that is max(30 bp, 0.5 × SVLEN) at defaults. MAPQ is not used in the verify decision.

**Use when:** You want to verify sequence-resolved VCF SV calls at the sequence level, or to flag sequence-level miscalls that coordinate-based benchmarks (Truvari) would miss.

```bash
# Verify a project-mode VCF against the same sample's haplotype assemblies
veritig --verify --vcf output/veritig_results/sample.projected.vcf --ref ref.fa \
        --h1 hap1.fa --h2 hap2.fa -o output/ -s sample

# Also works with any sequence-resolved VCF, e.g. PAV
veritig --verify --vcf calls.vcf --ref ref.fa \
        --h1 hap1.fa --h2 hap2.fa -o output/ -s sample

# Single haplotype
veritig --verify --vcf calls.vcf --ref ref.fa \
        --h1 hap1.fa -o output/ -s sample
```

The input VCF must be uncompressed. veritig reads it as plain text (no zlib or htslib is linked), so a bgzipped file opens without error but yields `Loaded 0 SV records` and an output VCF with no verified calls. Decompress first with `bgzip -d calls.vcf.gz` or `zcat calls.vcf.gz > calls.vcf`.

**Key options:**

| Option | Description | Default |
|--------|-------------|---------|
| `--vcf (-a)` | Input VCF to verify (uncompressed) | — |
| `--ref (-R)` | Linear reference FASTA (matching the VCF's coordinate system) | — |
| `--h1` | Haplotype 1 assembly FASTA | — |
| `--h2` | Haplotype 2 assembly FASTA (optional) | — |
| `--min-map-ratio (-M)` | Minimum aligned fraction of the reconstructed sequence | 0.85 |
| `--min-identity (-I)` | Minimum alignment identity of the reconstructed sequence | 0.85 |
| `--flank (-e)` | Reference bp taken on each side of the variant when building the expected sequence | 500 |
| `--gap-frac (-b)` | Gap threshold as a fraction of SVLEN | 0.5 |
| `--min-indel-gap (-d)` | Absolute floor (bp) for the gap threshold | 30 |

Only `--vcf`, `--ref` and `--h1` are required. With `--h1` alone, verification is single-haplotype: `VERIFY_HAP` can only be `H1` or `None`, and a verified record's GT becomes `1|0` — `Both` and `H2` are unreachable without `--h2`.

`--gap-frac`, `--min-indel-gap` and `--flank` are accepted on the command line but are not listed in `--help`. Their defaults were calibrated against verify-mode benchmarks and rarely need changing.

**Output:** `{sample}.verified.vcf` — the input VCF passed through with five new INFO fields (`VERIFIED`, `VERIFY_HAP`, `VERIFY_MAP_RATIO`, `VERIFY_IDENTITY`, `VERIFY_REASON`) added to every record. The last four were named `VAL_HAP`, `VAL_MAP_RATIO`, `VAL_IDENTITY` and `VAL_REASON` before v1.2.0. In addition, plus, for verified records only, a rewritten GT in the first sample column (`1|0` verified on H1, `0|1` on H2, `1|1` on both). This GT is a per-haplotype presence label: it says which assembly carries the sequence, it overwrites whatever genotype the input caller emitted (a PAV `0/1`, or `--project`'s `1/.`), and it is always written phased. It is only written when the record has a FORMAT column with a `GT` key and at least one sample column — a site-only VCF still gets the INFO fields but no GT. `--verify` assumes a single-sample VCF: only the first sample column is rewritten, so on a multi-sample VCF the other samples are left untouched while sample 1 is relabeled from the supplied `--h1`/`--h2` assemblies. See [Output Format](Output-Format#--verify-vcf-columns) for full details.
