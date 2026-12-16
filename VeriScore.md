# VeriScore

VeriScore is a continuous quality metric that summarizes mapping quality as a single value in [0, 1].

## Formulation

```
VeriScore = (R × I × C)^(1/3)
```

where:
- **R** = mapping ratio (alignment completeness): fraction of svtig bases aligned to the assembly
- **I** = alignment identity (accuracy): fraction of aligned bases that match
- **C** = mapping confidence, derived from MAPQ via Phred transformation:

```
C = 1 - 10^(-Q'/10),  where Q' = max(MAPQ, 3)
```

## Why Geometric Mean?

The geometric mean is chosen over the arithmetic mean or weighted sum because:

- **No compensation:** A perfect R cannot mask a poor I. The arithmetic mean would allow this.
- **Zero-dominant:** If any component is zero, VeriScore is zero.
- **Natural range:** The geometric mean of [0, 1] values is always in [0, 1], requiring no normalization.
- **Balanced:** No implicit weighting; a 10% drop in any metric reduces the score by ~3.4%.

## MAPQ Floor (Q = 3)

MAPQ = 0 occurs both for genuinely ambiguous mappings and as a default when the aligner cannot compute a meaningful quality. Applying the Phred transformation directly would yield C = 0, collapsing VeriScore to zero regardless of R and I.

The floor of Q' = 3 corresponds to C ≈ 0.50 (the maximum-entropy uninformative prior), which:
- Avoids discarding otherwise well-mapped sequences
- Still penalizes ambiguous placements
- Preserves information from R and I

## MAPQ Cap (Q = 60)

MAPQ values are capped at 60 to avoid numerical issues as C approaches 1.0.

## Computation Scope

VeriScore is computed independently for each **svtig–haplotype pair**. In concordance mode, each svtig is aligned to both H1 and H2 assemblies, producing a separate VeriScore for each alignment.

**Aggregate VeriScore.** The concordance summary reports two pairs of values. `mean_veriscore` and `median_veriscore` run over every row of the svtig report, that is every (svtig × haplotype) pair, with unmapped svtigs at 0. `mean_veriscore_per_svtig` and `median_veriscore_per_svtig` (v1.1.0) take one value per svtig, from the row selected for it, and leave out svtigs with no alignment. See [Output Format](Output-Format).

## Interpretation

| VeriScore | Interpretation |
|-----------|---------------|
| > 0.95 | High quality: near-complete mapping with high identity |
| 0.85 – 0.95 | Good quality: some alignment gaps or reduced identity |
| 0.70 – 0.85 | Marginal: significant gaps, may need inspection |
| < 0.70 | Low quality: poor mapping, likely discordant |

## Relationship to Concordance

Concordance is a binary classification: an svtig is concordant if `R ≥ τ_R` AND `I ≥ τ_I` (both default to 0.85). VeriScore provides a continuous ranking within both concordant and discordant groups, enabling finer-grained quality assessment.
