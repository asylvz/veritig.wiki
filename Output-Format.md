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
├── {sample}.verified.vcf              # --verify
├── paf/                               # minimap2 alignment files
│   ├── {sample}.svtig.H1.paf
│   ├── {sample}.svtig.H2.paf
│   ├── {sample}.sv.H1.paf
│   ├── {sample}.sv.H2.paf
│   ├── {sample}.filter.paf
│   ├── {sample}.compare.svtig1.paf
│   ├── {sample}.compare.svtig2.paf
│   ├── {sample}.project.H1.paf        # --project
│   ├── {sample}.project.H2.paf        # --project (phased only)
│   └── {sample}.project.untagged.paf  # --project (when --svtig3 provided)
└── detailed/                          # only with --detailed
    ├── {sample}.svtig.{hap}.details.tsv
    ├── {sample}.svtig.{hap}.summary.tsv
    ├── {sample}.svtig.{hap}.size_bins.tsv
    ├── {sample}.svtig.{hap}.svtype.tsv
    └── ...
```

### `--project` VCF columns

The projected VCF follows standard VCFv4.2 format. Per-record INFO fields include:

| Field | Description |
|-------|-------------|
| `SVTYPE` | INS, DEL, INV, or DUP |
| `SVLEN` | SV length (bp) |
| `END` | End coordinate |
| `SVTIG` | Source svtig name(s) — `|`-separated when merged across svtigs |

GT is `1|0`, `0|1`, or `1|1` for phased input (`--svtig1` + `--svtig2`); single-FASTA (unphased) input emits `1/.`.

### `--project` BED columns

The `.projected.bed` file is an extended BED-like table (9 columns) listing the same SVs as the VCF:

| Column | Description |
|--------|-------------|
| `#chrom` | Chromosome |
| `start` | 0-based start position (BED convention) |
| `end` | `start + svlen` for DEL/INV; `start + 1` for INS/DUP |
| `svtig_id` | Source svtig name |
| `svtype` | INS / DEL / DUP / INV |
| `svlen` | SV length (bp) |
| `mapq` | Mapping quality of the source alignment |
| `haplo` | `H1`, `H2`, `homo`, or `unphased` |
| `alt_seq` | ALT sequence (may be truncated for very long ALTs) |

### `--verify` VCF columns

The verified VCF is the input VCF passed through with five new INFO fields and (for verified records) an updated GT:

| Field | Type | Description |
|-------|------|-------------|
| `VERIFIED` | String | `yes` / `no` |
| `VAL_HAP` | String | `Both`, `H1`, `H2`, or `None` (where the call was verified) |
| `VAL_MAP_RATIO` | Float | Best aligned fraction of the reconstructed expected sequence |
| `VAL_IDENTITY` | Float | Best alignment identity of the reconstructed expected sequence |
| `VAL_REASON` | String | `verified_in_both`, `verified_in_H1`, `verified_in_H2`, `no_alignment`, `low_map_ratio`, `low_identity`, or `gap_inconsistent` |

GT is rewritten based on VAL_HAP: `1|1` (Both), `1|0` (H1), `0|1` (H2). For VAL_HAP = `None` the input GT is kept unchanged.

## Report Columns

### svtig report (`--concordance`)

| Column | Description |
|--------|-------------|
| `svtig_name` | Sequence name from FASTA |
| `svtig_size` | Sequence length |
| `haplotype` | Haplotype assignment (e.g., svtig1_H1, unmapped) |
| `combined_map_ratio` | Fraction of svtig aligned (accumulated across supplementary) |
| `aln_identity` | Alignment identity (arithmetic mean across records) |
| `mapq` | Mapping quality |
| `edit_dist` | Edit distance |
| `aln_score` | Alignment score |
| `ins_count` | Number of insertions (>50 bp) in CIGAR |
| `del_count` | Number of deletions (>50 bp) in CIGAR |
| `sv_count` | Total SV count (ins + del) |
| `sv_type` | SV type classification (INS, DEL, MIXED, NONE) |
| `concordant` | yes/no |
| `veriscore` | VeriScore value |

### SV report (`--validate`)

Same columns as svtig report, plus `contig` (target assembly contig name). Supplementary alignments are not accumulated; only the best primary alignment is retained.

### Concordance classification

An svtig/SV is **concordant** if:
- `mapping_ratio ≥ min_map_ratio` (default 0.85) **AND**
- `alignment_identity ≥ min_identity` (default 0.85)

Unmapped sequences are listed with `haplotype=unmapped`, all metrics at zero, and `veriscore=0`.

## Detailed Output (`--detailed`)

Per-haplotype analysis files in the `detailed/` subdirectory:

| File | Description |
|------|-------------|
| `*.details.tsv` | Per-svtig metrics for each haplotype mapping |
| `*.summary.tsv` | Aggregate statistics (counts, averages, mean/median VeriScore) |
| `*.size_bins.tsv` | Concordance by SV size range (50–100, 100–500, 500–1k, 1k–10k, 10k+) |
| `*.svtype.tsv` | Concordance by SV type (INS, DEL, MIXED, NONE) |
