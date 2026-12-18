# Output Format

All results are written to `veritig_results/` under the output directory.

## Directory Structure

```
veritig_results/
├── {sample}.stats.tsv                 # --stats
├── {sample}.svtig.report.tsv          # --concordance (per-svtig)
├── {sample}.svtig.concordance.tsv     # --concordance (summary)
├── {sample}.sv.report.tsv             # --validate (per-SV)
├── {sample}.sv.concordance.tsv        # --validate (summary)
├── {sample}.compare.tsv               # --compare
├── {sample}.filtered.fa               # --filter
├── {sample}.projected.vcf             # --project
├── {sample}.projected.bed             # --project (extended BED, see below)
├── {sample}.unmapped_svtigs.H1.tsv        # --project (phased)
├── {sample}.unmapped_svtigs.H2.tsv        # --project (phased)
├── {sample}.unmapped_svtigs.untagged.tsv  # --project (phased + --svtig3)
├── {sample}.unmapped_svtigs.tsv           # --project (unphased)
├── {sample}.verified.vcf              # --verify
├── {sample}.verify.summary.tsv        # --verify (svtype, total, verified, verified_pct)
├── {sample}.verify.expected.fa        # --verify (reconstructed expected sequences)
├── {sample}.verify.h1.paf             # --verify (not in paf/, lowercase h1)
├── {sample}.verify.h2.paf             # --verify (only with --h2)
├── paf/                               # minimap2 alignment files
│   ├── {sample}.svtig.H1.paf          # --concordance (svtig1 vs H1)
│   ├── {sample}.svtig.H2.paf          # --concordance (svtig1 vs H2)
│   ├── {sample}.svtig2.H1.paf         # --concordance --phase (svtig2 vs H1)
│   ├── {sample}.svtig2.H2.paf         # --concordance --phase (svtig2 vs H2)
│   ├── {sample}.sv.H1.paf
│   ├── {sample}.sv.H2.paf
│   ├── {sample}.filter.paf
│   ├── {sample}.compare.svtig1.paf
│   ├── {sample}.compare.svtig2.paf
│   ├── {sample}.project.H1.paf        # --project (phased, i.e. --svtig2 given)
│   ├── {sample}.project.H2.paf        # --project (phased)
│   ├── {sample}.project.paf           # --project (unphased, --svtig1 only)
│   └── {sample}.project.untagged.paf  # --project (phased + --svtig3)
└── detailed/                          # only with --detailed
    ├── {sample}.svtig.{set}_{hap}.details.tsv   # --concordance; {set}_{hap} is svtig1_H1, svtig1_H2,
    ├── {sample}.svtig.{set}_{hap}.summary.tsv   #   plus svtig2_H1, svtig2_H2 with --phase
    ├── {sample}.svtig.{set}_{hap}.size_bins.tsv
    ├── {sample}.svtig.{set}_{hap}.svtype.tsv
    ├── {sample}.sv.{hap}.details.tsv            # --validate; {hap} is H1 or H2
    ├── {sample}.sv.{hap}.summary.tsv
    ├── {sample}.sv.{hap}.size_bins.tsv
    └── {sample}.sv.{hap}.svtype.tsv
```

`--verify` writes its PAF and FASTA intermediates into the `veritig_results/` root, not into `paf/`. Note the lowercase `h1`/`h2` in those names, unlike the `H1`/`H2` used by the other modes. With `--skip-mapping` the two `.verify.h{1,2}.paf` files are read as existing inputs instead of being written. The `paf/` subdirectory is only created by `--concordance`, `--validate`, `--filter`, `--compare` and `--project`.

In phased mode `--concordance` maps both svtig sets against both haplotypes, producing four PAFs that match the four svtig_set/haplotype rows of `{sample}.svtig.concordance.tsv` one-to-one. The plain `svtig` stem holds svtig1; the `svtig2` stem holds svtig2.

### Concordance summary (`--concordance`)

`{sample}.svtig.concordance.tsv`, phased example:

```
svtig_set  haplotype  concordant  total  concordance_pct
svtig1     H1         1927        2812   68.5277
svtig1     H2         1935        2812   68.8122
svtig2     H1         1889        2730   69.1941
svtig2     H2         1878        2730   68.7912
mean_veriscore              0.94463
median_veriscore            0.979391
svtig1     both       1889        2812   67.1764
svtig1     assigned   1973        2812   70.1636
svtig2     both       1837        2730   67.2894
svtig2     assigned   1930        2730   70.696
all        assigned   3903        5542   70.4258
mean_veriscore_per_svtig    0.947684
median_veriscore_per_svtig  0.983364
paired_loci                 201
```

The first four rows count each svtig set against each haplotype assembly separately: of the 2,812 svtigs in svtig1, 1,927 are concordant with H1 and 1,935 with H2. `total` is the number of svtigs in the input FASTA, so an svtig with no alignment counts as not concordant.

The rows after the two VeriScore lines (added in v1.1.0) treat each svtig once. `both` is the number of svtigs concordant with both haplotypes. `assigned` is the number concordant with the haplotype assigned to them, and `all assigned` adds the two svtig sets (phased mode only). Use `assigned` when the svtig labels and the assemblies' H1/H2 labels come from independent phasing. The two then correspond at best in blocks, so an svtig tagged H1 may belong to the assembly's H2, and the single rows above count a correct svtig as not concordant.

**How a haplotype is assigned.** An svtig with no partner in the other set is assigned to the haplotype it is concordant with or, if that is both or neither, to the one with the higher VeriScore.

Two svtigs of the same locus, one in each set, are the two copies of that locus, so they get different haplotypes. The assignment in which both svtigs are concordant is used. If there is none, the one in which one of them is concordant is used. On a tie, the svtig with the highest VeriScore keeps that haplotype and its partner takes the other.

Svtigs of the same locus are recognised by name: SVarp gives them the same name apart from the leading `H1-` or `H2-`. `paired_loci` is their number. With other names no pairs are found.

`mean_veriscore` and `median_veriscore` run over every row of the svtig report, that is every (svtig × haplotype) pair of every svtig set, with unmapped svtigs at 0. `mean_veriscore_per_svtig` and `median_veriscore_per_svtig` take one value per svtig, from its `selected` row (see the svtig report below), and leave out svtigs that have none.

Only `--concordance` and `--validate` write files into `detailed/`. `--stats`, `--filter`, `--compare`, `--project` and `--verify` accept `--detailed` but write nothing there; the directory is still created and stays empty.

**Unmapped svtig lists.** `--project` writes one `*.unmapped_svtigs*.tsv` per input FASTA, listing svtigs with no reference alignment at all. Columns: `#svtig_name`, `size`, `sequence`. The file is written only when at least one svtig failed to align, so it may be absent. The full svtig sequence is included, which can make these files large. These sequences may represent insertions absent from the reference; they are not carried into the VCF or BED.

### `--project` VCF columns

The projected VCF follows standard VCFv4.2 format. Every record carries the following six INFO fields, emitted in this order: `SVTYPE;END;SVLEN;SVTIG;SVTIG_COUNT;ALN_MAPQ`.

| Field | Description |
|-------|-------------|
| `SVTYPE` | INS, DEL, INV, or DUP |
| `END` | For `DEL` and `INV`, POS plus the SV length (`POS + \|SVLEN\|`) — the last affected reference base. For `INS` and `DUP` the record is a point insertion, so `END = POS` and `END - POS` is 0; use `SVLEN` (or the ALT sequence length) for the inserted length. `DUP` is emitted as a sequence-resolved insertion, not as a spanning duplication record. |
| `SVLEN` | SV length in bp — **negative for DEL**, positive for INS, DUP and INV (matches the `##INFO=<ID=SVLEN>` header the tool emits) |
| `SVTIG` | Source svtig name(s) — `\|`-separated when merged across svtigs |
| `SVTIG_COUNT` | Number of distinct svtigs merged into this call (support count) |
| `ALN_MAPQ` | Maximum svtig alignment MAPQ across the supporting svtigs |

The `SVTIG` name list stops growing at about 200 characters and is then usually marked with a trailing `\|...`, so for heavily merged calls `SVTIG_COUNT` can be larger than the number of names shown.

#### FILTER values

| FILTER | Meaning |
|--------|---------|
| `PASS` | No filter applied |
| `Ambig` | The inserted sequence's median 15-mer abundance in the flanking reference window (half-width `max(2 x svlen, 5000)` bp) is >= 5, so the call lies in a repeat and its exact allele is uncertain. **Only INS and DUP records are ever tested; DEL and INV are never flagged `Ambig`.** |
| `Untagged` | Call derived only from `--svtig3` untagged svtigs; its `1\|1` GT is a default, not evidence |
| `Ambig;Untagged` | Both of the above |

Because only insertion-like events are screened, a `PASS` on a DEL or INV means only that no filter applied to it — not that the call was checked and passed. INV records are never flagged `Ambig`; with `--svtig3` a novel INV can still be flagged `Untagged`. Inversion detection in `--project` is loosely constrained; treat projected INV calls as low confidence.

GT records **which input FASTA the svtig came from**, not sequence-level evidence of phase: `1|0` = seen only in `--svtig1`, `0|1` = seen only in `--svtig2`, `1|1` = an H1 and an H2 call that matched on position and size and were merged (or a novel `--svtig3` untagged call, which defaults to `1|1` and is flagged `FILTER=Untagged`), `1/.` = unphased single-FASTA input. `--project` never reads the haplotype assemblies. Treat this GT as provisional; run `--verify` for an assembly-supported genotype.

### `--project` BED columns

The `.projected.bed` file is an extended BED-like table (9 columns) listing the same SVs as the VCF:

| Column | Description |
|--------|-------------|
| `#chrom` | Chromosome |
| `start` | 0-based start position (BED convention) |
| `end` | `start + svlen` for DEL/INV; `start + 1` for INS/DUP |
| `svtig_id` | Source svtig name(s) — `\|`-separated when several svtigs were merged into one call. Same content as the VCF `SVTIG` field; the number of supporting svtigs is in the VCF `SVTIG_COUNT` field. Long lists stop growing at about 200 characters, usually with a trailing `\|...` marker. |
| `svtype` | INS / DEL / DUP / INV |
| `svlen` | SV length (bp) |
| `mapq` | Mapping quality of the source alignment |
| `haplo` | `H1`, `H2`, `homo`, or `unphased` — same input-FASTA provenance as the VCF GT, not evidence-based phase |
| `alt_seq` | For INS/DUP, the inserted sequence only — the leading anchor base (a literal `N` placeholder) is stripped, and the sequence is written in full, never truncated. For DEL and INV, `.` (no payload sequence is written; INV is symbolic in the VCF). Also `.` when an INS/DUP has no sequence beyond the anchor. |

### `--verify` VCF columns

The verified VCF is the input VCF passed through with five new INFO fields and (for verified records) an updated GT:

| Field | Type | Description |
|-------|------|-------------|
| `VERIFIED` | String | `yes` / `no` |
| `VERIFY_HAP` | String | `Both`, `H1`, `H2`, or `None` (where the call was verified) |
| `VERIFY_MAP_RATIO` | Float | Best aligned fraction of the reconstructed expected sequence |
| `VERIFY_IDENTITY` | Float | Best alignment identity of the reconstructed expected sequence |
| `VERIFY_REASON` | String | Why the record has this result, see the two tables below |

The four `VERIFY_` fields were named `VAL_HAP`, `VAL_MAP_RATIO`, `VAL_IDENTITY` and `VAL_REASON` before v1.2.0. A script that reads the old names must be changed.

`VERIFY_REASON` of a record that was tested:

| Value | Meaning |
|-------|---------|
| `verified_in_both` | Verified in H1 and in H2 |
| `verified_in_H1`, `verified_in_H2` | Verified in one haplotype only |
| `low_map_ratio` | Less of the expected sequence aligned than `--min-map-ratio` |
| `low_identity` | The alignment identity is below `--min-identity` |
| `gap_inconsistent` | It aligned, but with an insertion, a deletion or a span difference as large as the gap threshold |
| `no_alignment` | The expected sequence was built and aligned to neither assembly |

`VERIFY_REASON` of a record that could not be tested (since v1.2.0, before that these records were written as `no_alignment`):

| Value | Meaning |
|-------|---------|
| `unsupported_type` | `SVTYPE` is not DEL, INS, DUP or INV, nor a subtype of the first three (for example BND, CNV or `INV:DUP`) |
| `symbolic_alt` | An INS or DUP whose ALT gives no inserted sequence (`<INS>`, `<DUP>`, or a single base) |
| `no_length` | No SVLEN, and the length cannot be taken from END or from the alleles |
| `no_flank` | The variant lies at the very start or end of the contig, so there is no flank |
| `pos_outside_contig` | POS is not on the contig, for example when the VCF and `--ref` are different builds |
| `contig_not_in_ref` | The contig of the record is absent from `--ref` |
| `too_short` | The reconstructed sequence is shorter than 100 bp |

> **Records that could not be tested** are not evidence against the call. They appear as `VERIFIED=no` with `VERIFY_MAP_RATIO=0` and `VERIFY_IDENTITY=0`, and they are counted in the denominator of the verified percentage in `{sample}.verify.summary.tsv`. Leave them out by their `VERIFY_REASON` when a rate over testable calls is wanted. The count per reason is also printed to stderr during the run (a line beginning `Skipped (`).

GT is rewritten based on VERIFY_HAP: `1|1` (Both), `1|0` (H1), `0|1` (H2). For VERIFY_HAP = `None` the input GT is kept unchanged.

### verify summary (`--verify`)

`{sample}.verify.summary.tsv` — one row per SVTYPE plus a final `TOTAL` row.

| Column | Description |
|--------|-------------|
| `svtype` | SV type (INS, DEL, INV, DUP), or `TOTAL` for the final row |
| `total` | Records of that type in the input VCF that were evaluated |
| `verified` | How many of those were verified |
| `verified_pct` | `100 * verified / total` |

## Report Columns

### svtig report (`--concordance`)

| Column | Description |
|--------|-------------|
| `svtig_name` | Sequence name from FASTA |
| `svtig_size` | Sequence length |
| `haplotype` | Haplotype assignment (e.g., svtig1_H1, unmapped) |
| `combined_map_ratio` | Fraction of svtig aligned: aligned bases summed over all alignment records of the svtig, capped at 1 |
| `aln_identity` | Alignment identity (arithmetic mean over the svtig's `tp:A:P` records, which include every piece of a split alignment) |
| `mapq` | Mapping quality (mean over the same records) |
| `edit_dist` | Edit distance |
| `aln_score` | Alignment score |
| `ins_count` | Number of insertions (>50 bp) in CIGAR |
| `del_count` | Number of deletions (>50 bp) in CIGAR |
| `sv_count` | Total SV count (ins + del) |
| `sv_type` | SV type classification: `INS`, `DEL`, `MIXED`, `NONE`, or `NA` for unmapped rows |
| `concordant` | yes/no |
| `veriscore` | VeriScore value |
| `selected` | `yes` on the row of the haplotype this svtig is assigned to (v1.1.0, see the concordance summary above). An `unmapped` row is always `yes`. Keeping the `selected = yes` rows gives one row per svtig. The exception is a paired svtig with no alignment to the haplotype it is assigned to, which has no `yes` row. |

### SV report (`--validate`)

Column order: `sv_name`, `sv_size`, `contig`, `haplotype`, `map_ratio`, `aln_identity`, `mapq`, `edit_dist`, `aln_score`, `ins_count`, `del_count`, `sv_count`, `sv_type`, `concordant`, `veriscore`.

Note the differences from the svtig report: the first two columns are `sv_name`/`sv_size` rather than `svtig_name`/`svtig_size`; `contig` (target assembly contig name) is the third column, not an appended one; and `map_ratio` is the best single primary alignment, not the `combined_map_ratio` accumulated across supplementary alignments. Supplementary alignments are skipped entirely here — for each SV only the primary alignment with the highest map ratio is kept, and that value also feeds `concordant` and `veriscore`.

`haplotype` is `H1`, `H2`, `Homo` (concordant on both haplotypes) or `unmapped`. Unmapped SVs are written with an empty `contig`, `sv_type=NA`, and all numeric metrics at zero.

### Concordance classification

An svtig/SV is **concordant** if:
- `mapping_ratio ≥ min_map_ratio` (default 0.85) **AND**
- `alignment_identity ≥ min_identity` (default 0.85)

Unmapped sequences are listed with `haplotype=unmapped`, `sv_type=NA`, all numeric metrics at zero, and `veriscore=0` (in the `--validate` report the `contig` field is also left empty). These rows are excluded from the `detailed/*.svtype.tsv` bins, which cover only the four mapped classes.

## Detailed Output (`--detailed`)

Per-haplotype analysis files in the `detailed/` subdirectory:

| File | Description |
|------|-------------|
| `*.details.tsv` | Per-svtig metrics for each haplotype mapping |
| `*.summary.tsv` | Aggregate statistics (counts, averages, mean/median VeriScore) |
| `*.size_bins.tsv` | Concordance by SV size range (50-100, 100-500, 500-1000, 1000-10000, 10000+) |
| `*.svtype.tsv` | Concordance by SV type (INS, DEL, MIXED, NONE) |
