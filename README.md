
# ATF6-UPR-human-colon

Single-cell reanalysis of paired human colonic polyp and normal tissue (GSE327909): the ATF6 branch of the unfolded protein response is set by cell identity, not disease state, and is dominated by plasma cells.

---

## Motivation

Chronic ATF6 activation restricted to the intestinal epithelium is sufficient to drive microbiota-dependent colon tumorigenesis in mice ([Coleman et al., *Gastroenterology* 2018](https://doi.org/10.1053/j.gastro.2018.07.028)), and the downstream metabolic consequences of that activation have since been mapped in detail ([Coleman et al., *Nature Metabolism* 2025](https://doi.org/10.1038/s42255-025-01350-6)). The authors note that single-cell transcriptomics will be needed to characterise the ATF6 transcriptional response at the cellular level.

The mouse model is epithelium-specific by construction. Human tissue is not. This reanalysis asks a prior question: **in human colon, which cells actually carry the ATF6 programme?** The answer bears directly on whether a bulk ATF6 chaperone signature measured in human tissue reports pathway activation or tissue composition.

## Data

[GSE327909](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE327909) — paired polyp and normal colonic mucosa from three patients (six samples), 10x single-cell RNA-seq.

After QC: **35,889 cells × 34,497 genes** (P1 7,364/7,638; P2 7,819/6,755; P3 3,367/2,946, normal/polyp).

## Approach

UPR branch activity was scored per cell with `scanpy.tl.score_genes` using three curated, non-overlapping gene sets:

| Branch | Genes |
|---|---|
| ATF6 | HSPA5, HSP90B1, HERPUD1, PDIA4, PDIA6, SEL1L, CALR, MANF, SDF2L1, HYOU1 |
| IRE1 | XBP1, DNAJB9, EDEM1, SEC61A1, DNAJC3, SRPRB, PDIA5 |
| PERK | ATF4, DDIT3, TRIB3, PPP1R15A, ASNS, CHAC1, SESN2, ATF3 |

The reported metric is **ATF6 preference** = ATF6 score − mean(IRE1, PERK). Because it is a difference between scores computed on the same cell, it is far less sensitive to capture depth than any single score, and it distinguishes *which branch* a cell engages from *how much* UPR it runs.

Batch integration with BBKNN across patients; Leiden clustering; compartments assigned by marker score and corrected per cluster.

## Results

### 1. Plasma cells dominate the ATF6 programme

| Compartment | ATF6 | ATF6 preference | n |
|---|---|---|---|
| Epithelial | 0.070 | 0.033 | 12,315 |
| Immune | 0.014 | 0.038 | 16,438 |
| Stromal | 0.149 | 0.051 | 3,153 |
| **Plasma** | **0.617** | **0.332** | 3,983 |

Adjusted for sequencing depth (log10 total counts) and donor:
**plasma vs epithelium = +0.254 (95% CI 0.244–0.265)**, against +0.033 for stroma and +0.017 for immune.

Consistent in all three patients (medians 0.405, 0.310, 0.265 vs 0.028, 0.044, 0.047; Mann–Whitney p < 1e-30 in each).

### 2. Plasma-cell abundance varies several-fold between samples

5.6%, 5.9%, 7.4%, 8.0%, 13.9%, 19.5% of cells across the six samples — a 3.5-fold range.

Taken with (1): a bulk ATF6 chaperone signature in human colonic tissue can differ between samples because of plasma-cell infiltration rather than epithelial ATF6 activation.

### 3. Within epithelium, UPR profile tracks cell state, not disease state

Two-way ANOVA on epithelial cells (n = 12,315), ATF6 preference ~ cluster + condition + patient:

| Term | Sum of squares | df |
|---|---|---|
| Cell state (cluster) | 136.44 | 12 |
| **Polyp vs normal** | **0.32** | 1 |
| Patient | 19.77 | 2 |

Cell state accounts for **~430× more variance** than polyp status. Condition remains nominally significant (p = 0.04) only because n is large; it explains 0.03% of total variance against 12.6% for cell state.

### 4. Positive control: goblet cells are IRE1-leaning

Goblet clusters (8, 9) are the only epithelial populations with IRE1 at or above baseline (+0.022, −0.005; every other cluster −0.07 to −0.18), recovering the established XBP1 dependency of the secretory lineage without being given that information.

## What is *not* claimed

- Immature colonocytes score highest on ATF6 preference, but their ATF6 and PERK scores rise together, consistent with general ER load rather than ATF6-selective signalling. This was examined and set aside.
- Cluster 7 (BEST4+) shows a polyp–normal difference, but with only 122 polyp cells it is not interpreted.
- Three patients. All findings are consistent across donors, but the cohort is small.
- Plasma cells genuinely hold more RNA than other cells. Adjusting for sequencing depth is therefore the conservative choice, not a neutral one; the effect survives it.

## Figure

![ATF6 preference across compartments and epithelial cell states](Bose_ATF6_colon.png)

**a**, ATF6 preference by compartment; boxes span all cells (whiskers 10th–90th percentile), open markers show per-patient medians. **b**, Plasma-cell share of each sample. **c**, Epithelial clusters paired by condition, with cell numbers. Clusters span the axis while most condition pairs are near-coincident; the two clusters with visible separation are among the smallest. Two-way ANOVA across all 12,315 epithelial cells attributes 430× more variance to cluster than to condition (sums of squares 136.4 vs 0.32).

## Reproducing

`ATF6_single_cell_colon.ipynb` runs end to end from the GEO accession in Google Colab. Requires `scanpy`, `bbknn`, `statsmodels`, `scipy`.

## References

- Coleman OI *et al. Gastroenterology* (2018). https://doi.org/10.1053/j.gastro.2018.07.028
- Coleman OI *et al. Nature Metabolism* (2025). https://doi.org/10.1038/s42255-025-01350-6
- Li *et al. Nature* (2026). https://doi.org/10.1038/s41586-025-10036-8

## Author

Meghna Bose — M.Sc. Life Sciences, Jawaharlal Nehru University, New Delhi
