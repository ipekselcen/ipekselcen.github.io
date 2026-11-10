---
layout: post
title: "Choosing the Analysis Before Choosing the Threshold"
date: 2026-11-08
description: Thoughts on experimental design, analysis choices, and why thresholds need context.
tags: RNA-seq ChIP-seq epigenetics methods reproducibility
categories: SciComm
related_posts: true
---

AI tools can help write code for an analysis. They can also make it easier to try a method or produce a plot. But the code does not decide whether the method answers the biological question, whether the samples support the comparison, or whether the result deserves the interpretation we want to give it.

That judgment has been on my mind as I work on two portfolio projects: a reanalysis of public RNA-seq data from *Dnmt1* knockout oligodendrocyte progenitor cells, and a ChIP-seq workflow related to our published H4K8ac study. The RNA-seq reanalysis is still in progress, and the ChIP-seq repository is not yet a reproducible version of the paper's analysis. I am not presenting new results from either project here. I am trying to be clearer about the decisions that need to come before them.

## Start with the experiment

Before choosing a tool or a cutoff, I want to know what was compared and how the samples were collected. Which samples are biological replicates? Are there batches, paired samples, or other covariates? Were controls processed in a way that makes the comparison meaningful?

These are not details to fix later in code. The design determines what can be estimated. A large number of reads cannot make up for too few independent biological samples, and a statistical model cannot untangle conditions that are completely confounded with batch.

## RNA-seq: decide what quantity you need

For a gene-level expression comparison, a count-based analysis may be appropriate. If the question is about transcript usage or alternative splicing, the analysis needs to preserve information relevant to those features. Those are different questions, and a workflow suited to one may not be enough for the other.

Quality control is also a decision point, not just a set of plots to pass. Read quality, mapping, library composition, sample relationships, and the annotation used can all affect interpretation. Trimming should address a demonstrated issue; it is not automatically beneficial for every dataset.

For differential expression, tools such as DESeq2 model count data and account for differences in library size and biological variability. The model still depends on the design and the data. With small numbers of replicates, uncertainty can be substantial, so I would be cautious about treating a short list of “significant” genes as the whole result.

## ChIP-seq: peak calling is not the comparison

In ChIP-seq, peak calling identifies regions with enrichment under a particular method and set of parameters. It does not, by itself, establish which regions differ between conditions. For a differential comparison, the biological replicates, controls, normalization, and statistical test all matter.

It is also important to distinguish a threshold used to call peaks from one used to report differential enrichment. A peak caller's q-value or score cutoff defines candidate regions; it is not a universal biological boundary. Histone modifications can have broad or more localized patterns, so the approach should fit the mark and the question.

In our H4K8ac paper, the authors reported higher H4K8ac occupancy at regions associated with progenitor, metabolic, and myelin-related genes in adult OPCs. They also reported that pharmacological inhibition of histone acetylation reduced expression of H4K8ac target genes and reduced OPC proliferation. That adds functional evidence, but the inhibitor acts on histone acetylation broadly; it does not isolate H4K8ac as the only cause of those effects.

## So, which threshold?

There isn't one FDR cutoff or fold-change threshold that is right for every study. A threshold should be chosen with the design, measurement, and biological question in mind. It should be stated clearly, and readers should be able to see what happens to the results under reasonable alternative choices.

For RNA-seq, an adjusted p-value addresses multiple testing, while an effect-size estimate describes the size and direction of a change. Those answer different questions. For ChIP-seq, peak-calling thresholds and differential-enrichment criteria also answer different questions. In either case, a threshold does not turn an association into a mechanism.

When I review an analysis, I want to ask:

- What is the experimental unit, and are the replicates independent?
- Does the model reflect the actual design?
- What does this cutoff filter, and why is it appropriate here?
- Do conclusions change under reasonable parameter choices?
- Are the reported observations measured directly, or inferred?
- What follow-up would distinguish competing explanations?

AI can help implement a model or check code, but I still need to understand what went into the model and whether its output addresses the question. A pipeline running without errors is useful; it is not evidence that the analysis is appropriate.

For now, the most important step in my two projects is not adding more thresholds or plots. It is verifying the sample metadata, finishing the workflows, and being able to explain each choice from the data and the question.

### References

1. Love MI, Huber W, Anders S. Moderated estimation of fold change and dispersion for RNA-seq data with DESeq2. *Genome Biology.* 2014;15:550. [doi:10.1186/s13059-014-0550-8](https://doi.org/10.1186/s13059-014-0550-8)
2. Conesa A, et al. A survey of best practices for RNA-seq data analysis. *Genome Biology.* 2016;17:13. [doi:10.1186/s13059-016-0881-8](https://doi.org/10.1186/s13059-016-0881-8)
3. Zhang Y, et al. Model-based Analysis of ChIP-Seq (MACS). *Genome Biology.* 2008;9:R137. [doi:10.1186/gb-2008-9-9-r137](https://doi.org/10.1186/gb-2008-9-9-r137)
4. Landt SG, et al. ChIP-seq guidelines and practices of the ENCODE and modENCODE consortia. *Genome Research.* 2012;22(9):1813-1831. [doi:10.1101/gr.136184.111](https://doi.org/10.1101/gr.136184.111)
5. Dansu DK, Selcen I, et al. Histone H4 acetylation differentially modulates proliferation in adult oligodendrocyte progenitors. *Journal of Cell Biology.* 2024;223(11):e202308064. [doi:10.1083/jcb.202308064](https://doi.org/10.1083/jcb.202308064)
