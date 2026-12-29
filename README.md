# Rice FKBP57 & FKBP73 Knockout Salt Stress RNA-seq

**Question:** How does knocking out FKBP57 or FKBP73 change the rice gene expression response to salt stress?

**Data:** GEO GSE331221, N4 wild-type, FKBP57 knockout, and FKBP73 knockout samples (3 control and 3 salt each; 18 samples total).

**Method:** PyDESeq2 interaction analysis (`~genotype*salt`), scatter plot, and PCA. Significant: adjusted p < 0.05 and at least two-fold change.

**Result:** 19 genes showed a significant salt-response change in FKBP57 knockout and 49 in FKBP73 knockout, with 2 genes shared in both (both shifted negatively).

**Quality check:** Control sample N4_C_3 was an outlier on PCA, and FKBP57 control replicates showed wide spread. Without N4_C_3, FKBP57 had 16 significant genes (9 of the original 19), while FKBP73 jumped to 1841 (all 49 of the original 49), with 7 shared genes in both (all negative).

**Limitation:** Small sample size, high variance in FKBP57 control replicates, and no gene function analysis or laboratory validation yet.
