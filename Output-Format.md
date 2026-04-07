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
├── paf/                               # minimap2 alignment files
│   ├── {sample}.svtig.H1.paf
│   ├── {sample}.svtig.H2.paf
│   ├── {sample}.sv.H1.paf
│   ├── {sample}.sv.H2.paf
│   ├── {sample}.filter.paf
│   ├── {sample}.compare.svtig1.paf
│   └── {sample}.compare.svtig2.paf
└── detailed/                          # only with --detailed
    ├── {sample}.svtig.{hap}.details.tsv
    ├── {sample}.svtig.{hap}.summary.tsv
    ├── {sample}.svtig.{hap}.size_bins.tsv
    ├── {sample}.svtig.{hap}.svtype.tsv
    └── ...
```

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
