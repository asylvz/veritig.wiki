# Modes and Usage

veritig provides five modes for different stages of svtig analysis.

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

## `--concordance` — Concordance Analysis

Measures how well svtig sequences map to each haplotype assembly. All mappings for each svtig are **accumulated**: mapping metrics are averaged across multiple alignments, and supplementary alignments contribute to a combined mapping ratio. The result is a concordance classification and VeriScore per svtig.

**Use when:** You want to measure overall mapping quality of svtigs against haplotype assemblies.

```bash
# Single haplotype
veritig --concordance --h1 hap1.fa --svtig1 svtigs.fa -o output/ -s sample_name

# Phased mode (both haplotypes)
veritig --concordance --h1 hap1.fa --svtig1 svtigs_h1.fa \
                      --h2 hap2.fa --svtig2 svtigs_h2.fa \
                      --phase -o output/ -s sample_name
```

**Phasing:** With `--phase`, veritig assigns each svtig to a haplotype by comparing concordance across H1 and H2. An svtig concordant with exactly one haplotype is assigned to that haplotype; concordant with both → homozygous; concordant with neither → unphased.

**Output:**
- `{sample}.svtig.report.tsv` — per-svtig metrics including VeriScore
- `{sample}.svtig.concordance.tsv` — summary with mean/median VeriScore

---

## `--validate` — SV Validation

Takes a single unphased FASTA and determines the haplotype of origin for each sequence. Unlike `--concordance --phase` which verifies pre-existing phasing from separate H1/H2 input files, validate infers phasing **de novo** from a single input.

Each sequence is aligned to both assemblies; only the best primary alignment (by mapping ratio) is retained per haplotype. Supplementary alignments are **not** accumulated. The sequence is assigned to the haplotype with the higher mapping ratio, or classified as homozygous if concordant with both.

**Use when:** Your input is a single unphased FASTA and you want to know which haplotype each sequence belongs to and how good its best alignment is.

```bash
veritig --validate --h1 hap1.fa --h2 hap2.fa --fasta svs.fa -o output/ -s sample_name
```

**Output:**
- `{sample}.sv.report.tsv` — per-SV metrics with haplotype assignment, target contig name, and VeriScore
- `{sample}.sv.concordance.tsv` — summary with mean/median VeriScore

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
