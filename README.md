# Rice FKBP57 & FKBP73 Knockout Salt Stress RNA-seq

**Question:** How does knocking out `FKBP57` or `FKBP73` change the way rice genes respond to salt stress?

**Data:** GEO GSE331221 (`N4` wild-type, `FKBP57` knockout, and `FKBP73` knockout; 3 control and 3 salt replicates each; 18 samples total, 28,647 genes after filtering low counts).

**Method:** PyDESeq2 interaction analysis (`~genotype*salt`, testing the `genotype:salt` interaction term), scatter plot comparison, and PCA for sample quality check. Significant: adjusted p < 0.05 and |log2FoldChange| >= 1.

**Result (all samples):**
- `FKBP57` vs `N4` interaction: **19** genes
- `FKBP73` vs `N4` interaction: **49** genes
- Shared in both knockouts: **2** genes (both shifted negatively)

**Quality check (PCA & outlier sensitivity):**
- PCA across all 18 samples (PC1: 48.2%, PC2: 24.9%) confirmed control sample `N4_C_3` is an outlier separated from `N4_C_1` and `N4_C_2`. It also showed high spread across `FKBP57_C` replicates.
- Without `N4_C_3`: `FKBP57` had **16** genes (9 of the original 19 retained), while `FKBP73` jumped to **1,841** genes (all 49 of the original 49 retained), with **7** genes shared in both (all negative in both knockouts: `Os08g0168000`, `Os01g0186000`, `Os02g0121700`, `Os11g0117400`, `Os10g0419400`, `Os07g0524900`, `Os02g0240100`).

**Limitation:** Small replicate count (n = 3 per group; n = 2 for `N4_C` when the outlier is removed), high replicate variance in `FKBP57_C`, shared `N4` reference samples across both models, and no functional annotation or laboratory validation yet.
