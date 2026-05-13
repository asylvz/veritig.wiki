# Modes and Usage

veritig provides seven modes for different stages of svtig analysis.

## Common Options

| Option | Description | Default |
|--------|-------------|---------|
| `--preset (-P)` | minimap2 preset (e.g., asm5, asm10, asm20) | asm10 |
| `--threads (-T)` | Number of threads for minimap2 | 16 |
| `--min-map-ratio (-M)` | Minimum mapping ratio for concordance | 0.85 |
| `--min-identity (-I)` | Minimum alignment identity for concordance | 0.85 |
| `--detailed (-D)` | Write additional analysis files | off |
| `--skip-mapping (-m)` | Skip minimap2, use existing PAF files | off |
| `--out (-o)` | Output folder path | current directory |
| `--sample (-s)` | Sample name | sample |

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
- An svtig is concordant when both R ≥ τ_R and I ≥ τ_I (defaults 0.85)
- VeriScore is computed from the combined R, I, and MAPQ

**Output:** Each svtig appears multiple times in the report — once per (svtig set × haplotype) pair. The same svtig may be concordant with H1 but not H2 (or vice versa); both rows are reported.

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

The `--phase` flag is for input format only: it tells veritig that two pre-phased svtig files are provided (svtig1 expected from H1, svtig2 from H2). All four (svtig set × haplotype) combinations are evaluated and reported separately, allowing dataset-level assessment of phasing quality.

**Output:**
- `{sample}.svtig.report.tsv` — per (svtig × haplotype) row: combined map ratio, identity, MAPQ, VeriScore, concordant flag
- `{sample}.svtig.concordance.tsv` — summary rates per (svtig set × haplotype)

---

## `--validate` — Best-mapping summary QC

Aligns svtigs to haplotype assemblies and reports **only the single best alignment per svtig**. Use when you want a one-line summary per svtig: where did this fit best, and how well?

**Algorithm:**
- Each svtig is aligned to H1 and H2 separately
- Only **primary alignments** are considered (supplementary discarded)
- For each svtig, the best primary alignment (highest mapping ratio) wins
- If concordant primaries exist in **both** haplotypes → the svtig is labeled `Homo`
- Single-haplotype best → labeled `H1` or `H2`
- VeriScore is computed from the best primary's R, I, and MAPQ

**Output:** Each svtig appears **once** in the report. The haplotype label (H1 / H2 / Homo) is a byproduct of the best-mapping selection — it tells you where the best fit was.

**Use when:**
- You want a compact one-line-per-svtig summary
- You don't need separate H1/H2 metrics, just the best
- You want a quick "where does this svtig belong?" answer

```bash
veritig --validate --h1 hap1.fa --h2 hap2.fa --fasta svs.fa -o output/ -s sample
```

**Output:**
- `{sample}.sv.report.tsv` — one row per svtig: target contig, haplotype label (H1/H2/Homo), best primary's map ratio, identity, MAPQ, VeriScore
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

**Output:** `{sample}.compare.tsv` with per-set metrics including concordance rate, average mapping ratio, average identity, average MAPQ, SV composition, and concordance percentages stratified by size bin (50–100 bp, 100–500 bp, 500 bp–1 kb, 1–10 kb, 10 kb+).

---

## `--project` — Linear projection of svtigs to VCF

An assembly-based SV caller that aligns input contigs (svtigs or any other FASTA) to a linear reference and extracts SV events (INS, DEL, INV, DUP) into a single-sample VCF. Conceptually similar to PAV or SVIM-asm. Bridges svtig pipelines to VCF-based downstream tools.

**Use when:** You need a VCF representation of the SVs in your svtig set.

Input is flexible — provide one, two, or three svtig FASTAs. Phased mode is automatically enabled when both `--svtig1` and `--svtig2` are given (no separate flag).

```bash
# Single FASTA (unphased input → unphased GT)
veritig --project --ref ref.fa --svtig1 svtigs.fa -o output/ -s sample

# Phased: H1 + H2 → merged VCF with phased GT (1|0, 0|1, 1|1)
veritig --project --ref ref.fa \
        --svtig1 svtigs_h1.fa --svtig2 svtigs_h2.fa \
        -o output/ -s sample

# Phased + SVarp untagged: H1 + H2 + untagged svtigs all merged into one VCF
veritig --project --ref ref.fa \
        --svtig1 svtigs_h1.fa --svtig2 svtigs_h2.fa --svtig3 svtigs_untagged.fa \
        -o output/ -s sample
```

**Key options:**

| Option | Description | Default |
|--------|-------------|---------|
| `--ref (-R)` | Linear reference FASTA | — |
| `--svtig3 (-U)` | SVarp untagged (unphased) svtigs FASTA, optional | — |
| `--min-svlen (-L)` | Minimum SV length emitted | 50 |
| `--min-mapq (-Q)` | Minimum svtig alignment MAPQ | 0 |
| `--dup-similarity (-C)` | Identity threshold to reclassify INS as DUP via self-similarity | 0.85 |

Internal tuning parameters (clustering, dedup, split-alignment, k-mer ambiguity, homozygous merging) use defaults calibrated on simulation and 1KG ONT data. See `--help` for the user-facing parameter set.

**Output:** `{sample}.projected.vcf` (plain VCF) with INS, DEL, INV, and DUP records, and `{sample}.projected.bed` listing the same calls in an extended BED-like format (chrom, start, end, svtig_id, svtype, svlen, mapq, haplo, alt_seq). The VCF documents the call source per record (`SVTIG=...` INFO field).

---

## `--verify` — Sequence-level VCF call verification

Tests each VCF SV call for sequence-level fidelity against haplotype-resolved diploid assemblies. Reconstructs the expected post-variant sequence and aligns it to each haplotype with a gap-aware acceptance criterion. Accepts VCFs from any SV caller (PAV, SVIM-asm, --project output, etc.).

**Use when:** You want to verify VCF SV calls (from any caller) at the sequence level, or to flag sequence-level miscalls that coordinate-based benchmarks (Truvari) would miss.

```bash
# Verify a project-mode VCF against the same sample's haplotype assemblies
veritig --verify --vcf sample.projected.vcf.gz --ref ref.fa \
        --h1 hap1.fa --h2 hap2.fa -o output/ -s sample

# Works with VCF from any caller (PAV, SVIM-asm, etc.)
veritig --verify --vcf calls.vcf --ref ref.fa \
        --h1 hap1.fa --h2 hap2.fa -o output/ -s sample
```

**Key options:**

| Option | Description | Default |
|--------|-------------|---------|
| `--vcf (-a)` | Input VCF to verify | — |
| `--ref (-R)` | Linear reference FASTA (matching the VCF's coordinate system) | — |
| `--h1` / `--h2` | Haplotype-resolved assembly FASTAs of the same sample | — |

Internal tuning parameters (flanking context size, gap-aware acceptance thresholds) use defaults calibrated against verify-mode benchmarks. See `--help` for the user-facing parameter set.

**Output:** `{sample}.verified.vcf` — the input VCF passed through with five new INFO fields (`VERIFIED`, `VAL_HAP`, `VAL_MAP_RATIO`, `VAL_IDENTITY`, `VAL_REASON`) and a GT updated for verified records. See [Output Format](Output-Format#--verify-vcf-columns) for full details.
