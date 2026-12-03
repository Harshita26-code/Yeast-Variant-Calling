# Yeast Variant Calling Pipeline

## Project Overview
This project focuses on developing an NGS variant-calling pipeline using *Saccharomyces cerevisiae* (baker's yeast).

The analysis uses sequencing data from NCBI SRA accession **SRR42112735** and the *S. cerevisiae* S288C reference genome.

## Tools & Technologies
- FastQC – Quality control
- MultiQC – QC report generation
- BWA – Sequence alignment
- SAMtools – BAM processing
- FreeBayes – Variant calling
- BCFtools – Variant filtering and analysis
- Linux (Ubuntu WSL)
- Conda

## Project Structure
```text
Yeast-Variant-Calling/
├── data/
│   ├── fastq/
│   ├── reference/
│   └── sample/
├── results/
│   ├── qc/
│   ├── alignment/
│   ├── variants/
│   └── reports/
├── scripts/
├── logs/
├── .gitignore
└── README.md
```

## Current Progress
- [x] Reference genome downloaded
- [x] SRA sequencing data converted to FASTQ
- [x] FASTQ quality control using FastQC
- [x] MultiQC report generated
- [ ] Reference genome indexing
- [ ] Read alignment using BWA
- [ ] BAM processing using SAMtools
- [ ] Variant calling using FreeBayes
- [ ] Variant filtering using BCFtools

## Dataset
- **SRA Accession:** SRR42112735
- **Organism:** Saccharomyces cerevisiae
- **Reference:** S288C (R64-1-1)

## Quality Control
FastQC and MultiQC were used to assess sequencing quality. The generated MultiQC report is available under `results/reports/`.

## Future Work
The next steps include reference indexing, sequence alignment, BAM processing, variant identification, and variant filtering.