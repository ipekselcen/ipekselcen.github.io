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
| Adult vs neonatal | O4+ OPCs, P60 vs P5, sorted and expanded in culture | untreated, 2 vs 3 | GSE263808 |
| Adult vs neonatal | PDGFRα+ OPCs, P60 vs P2, sorted directly from the brain | 3 vs 3 | GSE122446, GSE66047 |

All data are public on GEO. Every sample and its accession is listed in the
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

## Limitations

The PDGFRα+ P2 and P60 samples come from two separate studies with different
library kits, read lengths and sequencers. Age and batch are the same split,
so part of that comparison may reflect technical differences. The P60
samples also show lower Pdgfra and Cspg4 and higher Plp1 than P2. The O4+
comparison does not have this problem: both ages were processed together.

## Code

All scripts, environments and the sample sheet are in the
[GitHub repository]({{ page.github }}).
