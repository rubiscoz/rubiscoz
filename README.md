![Rubem Ferreira da Silva — Cancer genomics and transcriptomics. Coding DNA fragment, 5′ TCC ATC CTG GTG GCT 3′.](silva.svg)

<details>
<summary><strong>Can you find my last name in the DNA above?</strong></summary>

Read the coding strand from 5′ to 3′ in groups of three. Here’s how the fragment translates in the indicated reading frame.

| Coding DNA | TCC | ATC | CTG | GTG | GCT |
|:--|:--:|:--:|:--:|:--:|:--:|
| mRNA | UCC | AUC | CUG | GUG | GCU |
| Amino acid | Ser | Ile | Leu | Val | Ala |
| One-letter code | **S** | **I** | **L** | **V** | **A** |

Try it in R with [Biostrings](https://bioconductor.org/packages/Biostrings/).

```r
library(Biostrings)

signature_dna <- DNAString("TCCATCCTGGTGGCT")
as.character(translate(signature_dna))
# [1] "SILVA"
```

I designed this short fragment using the [standard genetic code](https://www.ncbi.nlm.nih.gov/Taxonomy/Utils/wprintgc.cgi#SG1). It represents part of a coding sequence in a chosen frame.

</details>

## What I study

**Why do some gastric tumors respond differently to low oxygen than others?** I use RNA sequencing and gene co-expression networks to study how hypoxia relates to ferroptosis, a form of cell death driven by iron-dependent lipid damage.

I’m a PhD student in Genetics and Molecular Biology at the Federal University of Pará (UFPA) in Belém, Brazil. I hold an MSc in Oncology and Medical Sciences and a degree in Biotechnology.

## Open teaching

### [Somatic variant analysis in R with maftools](https://rubiscoz.github.io/analise-variantes-maftools/)

How can 197 tumors account for 211 variant observations in *TP53*? In this beginner-friendly lesson in Portuguese, I use 431 gastric cancer samples from TCGA-STAD to explain how to count mutations, read an oncoplot and interpret variant allele frequencies.

[View the slides](https://rubiscoz.github.io/analise-variantes-maftools/) · [Read the R script](https://github.com/rubiscoz/analise-variantes-maftools/blob/main/scripts/analise_stad.R) · [Explore the Quarto project](https://github.com/rubiscoz/analise-variantes-maftools)

## Tools I use

| Research task | Tools |
| --- | --- |
| RNA-seq and co-expression analysis | Salmon, DESeq2, WGCNA |
| Somatic variant analysis | GATK, VEP, maftools |
| Reproducible workflows | Nextflow, Docker, Apptainer |
| Analysis and teaching | R, Python, Bash, Quarto |
