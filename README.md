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

## About me

I am a PhD student in Genetics and Molecular Biology at the Federal University of Pará (UFPA), Brazil. I hold a Master's degree in Oncology and Medical Sciences and a Bachelor's degree in Biotechnology.

My research focuses on cancer genomics and transcriptomics, with an emphasis on the computational analysis of next-generation sequencing (NGS) data. I work with somatic variant analysis, mutational signatures, differential gene expression, and gene set enrichment analysis (GSEA).

I am particularly interested in integrating genomic and transcriptomic data to investigate tumor heterogeneity and the molecular mechanisms underlying cancer development and progression.

## Research interests

- Somatic variant analysis and functional annotation
- Mutational signatures and mutational processes
- Cancer genomics and transcriptomics
- Differential gene expression analysis
- Gene set enrichment analysis (GSEA)
- Gene co-expression networks
- Multi-omics data integration
| Reproducible workflows | Nextflow, Docker, Apptainer |
| Analysis and teaching | R, Python, Bash, Quarto |
