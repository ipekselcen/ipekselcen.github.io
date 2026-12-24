---
layout: page
title: Neonatal vs Adult OPC Transcriptomes
description: An end-to-end RNA-seq reanalysis of Dansu, Selcen et al. 2024 on the current mouse genome.
img: assets/img/h4k8ac-rnaseq/o4_P60_vs_P5_volcano.png
importance: 4
category: work
github: https://github.com/ipekselcen/opc-h4k8ac-reanalysis
chart:
  plotly: true
toc:
  sidebar: left
---

## Overview

Oligodendrocyte progenitor cells (OPCs) persist into adulthood, but adult OPCs
divide and differentiate more slowly than neonatal ones. In
[Dansu, Selcen et al. (2024, *J Cell Biol*)](https://doi.org/10.1083/jcb.202308064)
we linked this difference to the histone mark H4K8ac.

Here I reanalyze the RNA-seq from that study starting from the raw reads,
using the current mouse reference genome (GRCm39/mm39, GENCODE M39) instead
of mm10. The goal is to test whether the main results hold with an
independent, fully reproducible pipeline.

## Data

| Comparison | Cells | Samples | Source |
|---|---|---|---|
| Adult vs neonatal | O4+ OPCs, P60 vs P5, sorted and expanded in culture | untreated, 2 vs 3 | [GSE263808](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE263808) [1] |
| Adult vs neonatal | PDGFRα+ OPCs, P60 vs P2, sorted directly from the brain | 3 vs 3 | P60: [GSE122446](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE122446) [3]; P2: [GSE66047](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE66047) [2] |
| OPC vs oligodendrocyte | PDGFRα+ OPCs, P2, vs Plp1-GFP+ oligodendrocytes (OLs), P18, both sorted directly from the brain | 3 vs 3 | [GSE66047](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE66047) [2] |

All data are public on GEO; the original studies are listed under
[References](#references). Every sample and its accession is listed in the
[sample sheet](https://github.com/ipekselcen/opc-h4k8ac-reanalysis/blob/main/config/samples_rnaseq.tsv).

## Approach

```text
for each sample:
    download raw reads from SRA and check the file is complete   # sra-tools
    trim adapters and drop low-quality reads                     # fastp
    count reads per transcript, GENCODE M39 (GRCm39)             # salmon

for each comparison (PDGFRα+ P60 vs P2, O4+ P60 vs P5):
    add transcript counts up to genes                            # tximport
    keep genes with ≥ 10 reads in as many samples as the smaller group
    test adult vs neonatal                                       # DESeq2
    call a gene changed if FDR < 0.01 (PDGFRα+) or 0.05 (O4+)
        and |log2FC| > 1                                         # as in the paper
    save the gene table and volcano plot
    rank all genes by the DESeq2 statistic and run GSEA
        on MSigDB Hallmark and GO Biological Process sets       # fgsea

for lipid pathways (cholesterol, fatty acids, myelin lipids):
    GSEA within each clean comparison (O4+ age; P2 OPC vs P18 OL)
    score each sample: average rank of the pathway's genes
        in that sample's own expression list (0 = lowest, 1 = highest)
```

Adapters were trimmed because up to half of the reads contained them, and salmon
does not clip them by default. Salmon was chosen because it fits in 16 GB of
memory. The full scripts, with pinned tool
versions, are in the [repository]({{ page.github }}).

## Results

### O4+ OPCs, P60 vs P5

Both ages come from the same study and were sequenced together, so this is the
cleaner of the two comparisons.

| | Higher in P60 | Lower in P60 |
|---|---|---|
| Dansu, Selcen et al. 2024 (mm10) | 401 | 420 |
| This reanalysis (mm39) | 493 | 540 |

The reanalysis finds somewhat more changed genes than the paper, in the same
range and balance. The difference is expected from the newer genome annotation
and a different quantification pipeline.

<style>
  /* Small figures that enlarge when the cursor is over them. */
  .zoom-on-hover { transition: transform 0.25s ease; transform-origin: top center; position: relative; z-index: 1; }
  .zoom-on-hover:hover { transform: scale(1.8); z-index: 10; }
  /* Interactive charts: a little narrower than the text, centred. */
  pre.unloaded + div { max-width: 80%; margin: 0 auto; }
</style>

<div class="row justify-content-center">
  <div class="col-4 col-md-3 mt-3 mt-md-0">
    {% include figure.liquid loading="eager" path="assets/img/h4k8ac-rnaseq/o4_P60_vs_P5_pca.png" class="img-fluid rounded z-depth-1 zoom-on-hover" %}
  </div>
</div>
<div class="caption">
  Samples separate by age on the first principal component (77% of the variance).
  Hover over the plot to enlarge it.
</div>

```plotly
{% include h4k8ac-rnaseq/o4_P60_vs_P5_volcano.json %}
```
<div class="caption">
  Each dot is a gene; hover over a dot to see its name. Dashed lines mark the
  cutoffs (FDR &lt; 0.05, |log2FC| &gt; 1). Drag to zoom in; double-click to zoom
  back out.
</div>

Gene set enrichment analysis (GSEA) uses every gene, not only the significant
ones, and asks which processes shift together. In 26 of the 50 MSigDB Hallmark
sets, adult O4+ cells show higher cell-cycle and DNA replication programs
(E2F targets, G2M checkpoint, MYC targets), mTORC1 signaling and cholesterol
homeostasis, and lower fatty acid metabolism and oxidative phosphorylation.
These O4+ cells were sorted and then expanded in culture before sequencing, so
their cell-cycle programs reflect growth in culture rather than the brain.

```plotly
{% include h4k8ac-rnaseq/o4_P60_vs_P5_gsea_hallmark.json %}
```
<div class="caption">
  Hallmark gene sets changed between P60 and P5 O4+ OPCs (adjusted p &lt; 0.05):
  the 10 strongest in each direction, 17 of 26. Navy: higher in P60. Red: lower in P60. Hover over a bar to see its
  leading-edge genes, the genes that drive the result.
</div>

### PDGFRα+ OPCs, P60 vs P2

This comparison finds about ten times more changed genes: 4,852 higher and
5,381 lower in P60 (FDR &lt; 0.01, |log2FC| &gt; 1). The P60 samples have almost
no Pdgfra or Cspg4 (under 2 TPM, against 90–360 at P2) and two to five times
more Plp1. Together with the batch problem below, this suggests the P60 cells
are partly differentiating oligodendrocytes, so I treat this comparison as
provisional. Unlike the O4+ cells, these were sorted directly from the brain,
and here cell-cycle programs are lower in P60.

```plotly
{% include h4k8ac-rnaseq/pdgfra_P60_vs_P2_volcano.json %}
```
<div class="caption">
  Each dot is a gene; hover over a dot to see its name. Dashed lines mark the
  cutoffs (FDR &lt; 0.01, |log2FC| &gt; 1).
</div>

```plotly
{% include h4k8ac-rnaseq/pdgfra_P60_vs_P2_gsea_hallmark.json %}
```
<div class="caption">
  Hallmark gene sets changed between P60 and P2 PDGFRα+ OPCs (adjusted p &lt; 0.05):
  the 10 strongest in each direction, 12 of 29. Hover over a bar to see its leading-edge genes.
</div>

### Cell-cycle genes go in opposite directions

E2F targets, a set of 200 cell-cycle and DNA replication genes, is the
strongest Hallmark result in both comparisons, but with opposite signs. In the
cultured O4+ cells these genes are higher at P60; in the PDGFRα+ cells taken
straight from the brain they are lower at P60, as expected for adult OPCs,
which divide more slowly. Culture conditions can therefore reverse an in vivo
age difference, which matters when interpreting the O4+ results.

<div class="row justify-content-center">
  <div class="col-md-10 mt-3 mt-md-0">
    {% include figure.liquid loading="eager" path="assets/img/h4k8ac-rnaseq/gsea_e2f_targets_enrichment.png" class="img-fluid rounded z-depth-1" %}
  </div>
</div>
<div class="caption">
  GSEA enrichment plots for Hallmark E2F targets. Genes are ranked from most
  higher in P60 (left) to most lower in P60 (right); each tick is a gene of the
  set. A peak on the left means the set is higher in P60, a dip on the right
  means it is lower.
</div>

### Lipid programs

Myelin is about 70% lipid by dry weight, so oligodendrocytes have to make cholesterol and
specialised lipids on a large scale. I scored six lipid pathways, each a short
list of well-known enzymes and transporters, in every sample. The score is the
average rank of the pathway's genes within that sample's own expression list, so
it can be compared across studies: a batch effect that shifts all genes together
does not change ranks.

<div class="row justify-content-center">
  <div class="col-md-10 mt-3 mt-md-0">
    {% include figure.liquid loading="eager" path="assets/img/h4k8ac-rnaseq/lipid_pathway_scores.png" class="img-fluid rounded z-depth-1" %}
  </div>
</div>
<div class="caption">
  Lipid pathway scores per sample. PDGFRα+ OPCs and OLs were sorted directly
  from the brain; O4+ OPCs were sorted and expanded in culture.
</div>

**Becoming an oligodendrocyte means building lipids.** From P2 OPCs to P18 OLs
(one study), cholesterol synthesis, fatty acid synthesis and the myelin
galactolipid enzymes all rise (GSEA NES 2.4, 1.6 and 2.1). Ugt8a, which makes
galactocerebroside, goes from about 1,000 to 3,400 TPM, and Aspa from 5 to 380.
Fatty acid breakdown does not rise.

**Cultured O4+ OPCs keep the myelin-lipid program off.** At both ages, the
myelin lipid enzymes (Ugt8a, Fa2h, Gal3st1, Elovl7) are about 10- to 60-fold lower in
O4+ OPCs than in brain-sorted PDGFRα+ OPCs, even though O4 normally marks a
later stage. Instead, the cultured cells express high levels of cholesterol
export genes: Apoe is about nine times higher at P5 and three times higher at P60. In the brain, astrocytes supply
cholesterol through ApoE; OPCs grown alone may take on that role. Culture
appears to reshape lipid handling more than age does. Effects this large are
unlikely to be technical, but the two groups differ in study, age (P2 vs P5)
and culture, so smaller differences between them should not be over-read.

**Adult O4+ OPCs look cholesterol-hungry.** Compared with neonatal O4+ OPCs,
adult cells express more cholesterol synthesis genes (Hmgcr, Sqle, Dhcr24) and
the uptake receptor Ldlr (2.4-fold), and less of the export genes Apoe, Abca1
and Abcg1. Synthesis and uptake are switched on by SREBP2 when cholesterol in
the cell runs low; export is switched on by LXR when it is in excess. Both
point the same way: the cells sense a shortfall, consistent with higher
cholesterol demand rather than build-up, and fatty acid oxidation is also
lower. Adult O4+ cells were also dividing more in culture, and dividing cells
need cholesterol for new membrane, so this may reflect their growth state.

Cholesterol synthesis and histone acetylation both draw on acetyl-CoA. Whether
acetyl-CoA links the adult cells' metabolism to their higher H4K8ac is an open
question that these data raise but cannot answer: they measure transcripts, not
cholesterol or metabolite levels.

## Limitations

The PDGFRα+ P2 and P60 samples come from two separate studies with different
library kits, read lengths and sequencers. Age and batch are the same split,
so part of that comparison may reflect technical differences. The P60
samples also show lower Pdgfra and Cspg4 and higher Plp1 than P2. The O4+
comparison does not have this problem: both ages were processed together.

## Code

All scripts, environments and the sample sheet are in the
[GitHub repository]({{ page.github }}).

## References

**Data**

1. Dansu DK\*, Selcen I\*, Sauma S, Prentice E, Huang D, Li M, Moyon S, Casaccia P.
   Histone H4 acetylation differentially modulates proliferation in adult
   oligodendrocyte progenitors. *J Cell Biol* 223(11):e202308064 (2024).
   [doi:10.1083/jcb.202308064](https://doi.org/10.1083/jcb.202308064).
   O4+ OPC RNA-seq, GEO GSE263808. \*Co-first authors.
2. Moyon S, Huynh JL, Dutta D, *et al.*, Casaccia P. Functional characterization
   of DNA methylation in the oligodendrocyte lineage. *Cell Rep* 15(4):748–760
   (2016). [doi:10.1016/j.celrep.2016.03.060](https://doi.org/10.1016/j.celrep.2016.03.060).
   P2 PDGFRα+ OPC and P18 OL RNA-seq, GEO GSE66047.
3. Moyon S, Frawley R, Marechal D, *et al.*, Casaccia P. TET1-mediated DNA
   hydroxymethylation regulates adult remyelination in mice. *Nat Commun*
   12:3359 (2021). [doi:10.1038/s41467-021-23735-3](https://doi.org/10.1038/s41467-021-23735-3).
   P60 PDGFRα+ OPC and P60 OL RNA-seq, GEO GSE122446.

**Methods and resources**

4. Mudge JM, *et al.* GENCODE 2025: reference gene annotation for human and
   mouse. *Nucleic Acids Res* 53(D1):D966–D975 (2025).
   [doi:10.1093/nar/gkae1078](https://doi.org/10.1093/nar/gkae1078). Release M39 used.
5. Chen S, *et al.* fastp: an ultra-fast all-in-one FASTQ preprocessor.
   *Bioinformatics* 34(17):i884–i890 (2018).
   [doi:10.1093/bioinformatics/bty560](https://doi.org/10.1093/bioinformatics/bty560).
6. Patro R, *et al.* Salmon provides fast and bias-aware quantification of
   transcript expression. *Nat Methods* 14(4):417–419 (2017).
   [doi:10.1038/nmeth.4197](https://doi.org/10.1038/nmeth.4197).
7. Soneson C, Love MI, Robinson MD. Differential analyses for RNA-seq:
   transcript-level estimates improve gene-level inferences. *F1000Res* 4:1521
   (2015). [doi:10.12688/f1000research.7563.2](https://doi.org/10.12688/f1000research.7563.2).
8. Love MI, Huber W, Anders S. Moderated estimation of fold change and
   dispersion for RNA-seq data with DESeq2. *Genome Biol* 15(12):550 (2014).
   [doi:10.1186/s13059-014-0550-8](https://doi.org/10.1186/s13059-014-0550-8).
9. Korotkevich G, *et al.* Fast gene set enrichment analysis. *bioRxiv* (2016).
   [doi:10.1101/060012](https://doi.org/10.1101/060012).
10. Liberzon A, *et al.* The Molecular Signatures Database (MSigDB) hallmark
    gene set collection. *Cell Syst* 1(6):417–425 (2015).
    [doi:10.1016/j.cels.2015.12.004](https://doi.org/10.1016/j.cels.2015.12.004).
11. Castanza AS, *et al.* Extending support for mouse data in the Molecular
    Signatures Database (MSigDB). *Nat Methods* 20(11):1619–1620 (2023).
    [doi:10.1038/s41592-023-02014-7](https://doi.org/10.1038/s41592-023-02014-7).
12. Gene Ontology Consortium. The Gene Ontology knowledgebase in 2023.
    *Genetics* 224(1):iyad031 (2023).
    [doi:10.1093/genetics/iyad031](https://doi.org/10.1093/genetics/iyad031).
13. Ewels P, *et al.* MultiQC: summarize analysis results for multiple tools
    and samples in a single report. *Bioinformatics* 32(19):3047–3048 (2016).
    [doi:10.1093/bioinformatics/btw354](https://doi.org/10.1093/bioinformatics/btw354).
