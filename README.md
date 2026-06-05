# Somatic Variant Calling Pipeline for COLO829 Melanoma: From Raw FASTQ to Driver Mutation Discovery
![GitHub](https://img.shields.io/badge/Bioinformatics-Cancer_Genomics-blue)

![Workflow](https://img.shields.io/badge/Workflow-Somatic_Variant_Calling-success)

![GATK](https://img.shields.io/badge/GATK-4.6.2.0-orange)

![VEP](https://img.shields.io/badge/VEP-115-green)

![License](https://img.shields.io/badge/License-MIT-yellow)

![Platform](https://img.shields.io/badge/Platform-Linux-lightgrey)
## Workflow Overview

![Workflow](figures/workflow.png)

## Overview

This project presents an end-to-end somatic variant calling workflow using the COLO829 melanoma tumor-normal paired dataset. The analysis begins with raw FASTQ files and progresses through quality control, read trimming, alignment, post-alignment processing, somatic variant calling, contamination estimation, variant filtering, and functional annotation.

The primary objective was to identify high-confidence somatic mutations and investigate their potential biological significance. The workflow culminated in the identification of the well-known melanoma driver mutation **BRAF p.V600E**.

---

## Objectives

* Assess sequencing quality before and after preprocessing.
* Remove adapters and low-quality bases.
* Align sequencing reads to the human reference genome (GRCh38).
* Evaluate alignment quality and duplicate reads.
* Detect somatic mutations using a tumor-normal strategy.
* Estimate sample contamination and filter false positives.
* Annotate variants with Ensembl Variant Effect Predictor (VEP).
* Prioritize biologically relevant mutations.

---

## Dataset

**Source:** EMBL-EBI Cancer Genomics and Transcriptomics Training

**Samples**

| Sample    | Type           |
| --------- | -------------- |
| COLO829T  | Melanoma Tumor |
| COLO829BL | Matched Normal |

**Reference Genome**

* GRCh38 (Chromosome 7 training subset)

---

## Workflow

```text
Raw FASTQ
│
├── FastQC
├── MultiQC
│
▼
Trimmomatic
│
▼
Post-trimming QC
│
├── FastQC
├── MultiQC
│
▼
BWA-MEM Alignment
│
▼
SAM → BAM
│
▼
Sort + Index
│
▼
Alignment QC
│
├── samtools flagstat
├── samtools stats
│
▼
MarkDuplicates
│
▼
Mutect2
│
▼
GetPileupSummaries
│
▼
CalculateContamination
│
▼
FilterMutectCalls
│
▼
PASS Somatic Variants
│
▼
VEP Annotation
│
▼
Driver Mutation Discovery
│
▼
BRAF V600E
```

---

## Software and Tools

| Tool                   | Purpose                      |
| ---------------------- | ---------------------------- |
| FastQC                 | Raw read quality assessment  |
| MultiQC                | Aggregated QC reporting      |
| Trimmomatic            | Adapter and quality trimming |
| BWA-MEM                | Read alignment               |
| Samtools               | BAM processing and QC        |
| GATK MarkDuplicates    | Duplicate marking            |
| GATK Mutect2           | Somatic variant calling      |
| GetPileupSummaries     | Contamination estimation     |
| CalculateContamination | Tumor contamination analysis |
| FilterMutectCalls      | Variant filtering            |
| Ensembl VEP            | Functional annotation        |

---

## Key Commands

### Alignment

```bash
bwa mem -t 4 \
-R '@RG\tID:COLO829\tSM:COLO829T\tLB:COLO829\tPL:ILLUMINA' \
reference/chr7.fa \
trimmed/COLO829T.R1.fastq.gz \
trimmed/COLO829T.R2.fastq.gz \
> alignment/COLO829T.sam
```

### Somatic Variant Calling

```bash
gatk Mutect2 \
-R reference/chr7.fa \
-I alignment/COLO829T.markdup.bam \
-tumor COLO829T \
-I alignment/COLO829BL.markdup.bam \
-normal COLO829BL \
-O mutect2/COLO829.unfiltered.vcf.gz
```

### Functional Annotation

```bash
vep \
-i mutect2/COLO829.filtered.pass.vcf \
-o annotation/COLO829.vep.vcf \
--cache \
--dir_cache /media/ambuj/A/vep \
--assembly GRCh38 \
--vcf \
--canonical \
--force_overwrite
```

---

## Results

### Alignment Quality

| Metric                | Normal | Tumor  |
| --------------------- | ------ | ------ |
| Mapping Rate          | ~100%  | ~100%  |
| Properly Paired Reads | ~99.8% | ~99.8% |

### Coverage

| Sample    | Mean Coverage |
| --------- | ------------- |
| COLO829BL | 0.46×         |
| COLO829T  | 1.62×         |

### Contamination

| Sample   | Contamination |
| -------- | ------------- |
| COLO829T | 0.26%         |

### Variant Calling

| Metric        | Count |
| ------------- | ----- |
| Raw Variants  | 3205  |
| PASS Variants | 2531  |

### VEP Annotation Summary

| Consequence             | Count |
| ----------------------- | ----- |
| Intron Variant          | 1487  |
| Intergenic Variant      | 718   |
| Upstream Gene Variant   | 119   |
| Downstream Gene Variant | 86    |
| Missense Variant        | 12    |
| Stop Gained             | 1     |

### Variant Classes

| Class        | Count |
| ------------ | ----- |
| SNV          | 2472  |
| Substitution | 42    |
| Deletion     | 9     |
| Insertion    | 8     |

---
## Quality Control

### Pre-trimming QC

![Pre QC](figures/pre_qc_multiqc.png)

Initial FastQC and MultiQC reports were generated to assess sequencing quality, adapter contamination, GC content, and sequence duplication levels before preprocessing.

---

### Post-trimming QC

![Post QC](figures/post_qc_multiqc.png)

Post-trimming quality assessment confirmed successful adapter removal and improved read quality, ensuring reliable downstream alignment and variant calling.

---

## Alignment Quality Assessment

### Normal Sample (COLO829BL)

![Normal Flagstat](figures/flagstat_normal.png)

### Tumor Sample (COLO829T)

![Tumor Flagstat](figures/flagstat_tumor.png)

Alignment statistics showed excellent mapping performance with approximately 100% mapping rates and ~99.8% properly paired reads in both tumor and normal samples.

---

## Contamination Estimation

![Contamination](figures/contamination_table.png)

Estimated contamination:

| Sample   | Contamination |
| -------- | ------------- |
| COLO829T | 0.26%         |

The low contamination level indicates excellent sample purity and provides confidence in downstream somatic variant calls.

---

## Variant Annotation Summary

![VEP Summary](figures/vep_summary.png)

Ensembl VEP annotation identified:

| Metric               | Count |
| -------------------- | ----- |
| PASS Variants        | 2531  |
| Affected Genes       | 1063  |
| Missense Variants    | 12    |
| Stop Gained Variants | 1     |

Most variants were intronic or intergenic, while a subset affected protein-coding regions and were prioritized for biological interpretation.

---

## Driver Mutation Discovery

### BRAF p.V600E

![BRAF V600E](figures/braf_v600e.png)

One of the most significant findings from this analysis was the identification of the melanoma driver mutation **BRAF p.V600E**.

This mutation is a well-characterized oncogenic alteration that constitutively activates the MAPK signaling pathway and serves as an important therapeutic target in melanoma.


## Key Biological Finding

### BRAF p.V600E

One of the most significant findings from this analysis was the identification of the **BRAF p.V600E** mutation.

This mutation is:

* A well-established melanoma driver mutation.
* Frequently observed in cutaneous melanoma.
* Associated with constitutive activation of the MAPK signaling pathway.
* A clinically relevant therapeutic target.

The successful identification of BRAF p.V600E demonstrates the effectiveness of the workflow for detecting biologically meaningful somatic variants.

---

## Challenges and Troubleshooting

Throughout the project, several technical challenges were encountered and resolved:

| Issue                                    | Resolution                                |
| ---------------------------------------- | ----------------------------------------- |
| Trimmomatic output file errors           | Created correct output directories        |
| FASTQ path issues during alignment       | Corrected file locations and naming       |
| SAM to BAM conversion errors             | Used appropriate samtools commands        |
| Missing reference dictionary for Mutect2 | Generated chr7.dict with GATK             |
| VEP cache mismatch                       | Installed matching VEP 115 cache          |
| Strelka dependency conflicts             | Continued analysis using Mutect2 workflow |

These troubleshooting steps improved understanding of NGS pipeline management and bioinformatics software ecosystems.

---

## Limitations

This analysis used the chromosome 7 subset of the COLO829 dataset provided for training purposes.

As a result:

* Coverage is lower than a full whole-genome analysis.
* Variant counts do not represent the complete tumor genome.
* Results should be interpreted as a workflow demonstration and educational analysis.

---

## Skills Demonstrated

* Cancer Genomics
* Somatic Variant Calling
* Next-Generation Sequencing (NGS)
* Linux Command Line
* GATK Best Practices
* Variant Annotation
* Tumor-Normal Analysis
* Bioinformatics Workflow Development
* Troubleshooting and Pipeline Debugging
* Data Interpretation and Biological Insight

---

## Future Improvements

* Whole-genome analysis using complete COLO829 datasets.
* Integration of Strelka2 and additional variant callers.
* Variant prioritization using COSMIC and ClinVar.
* Visualization using IGV.
* Generation of MAF files and downstream analysis using maftools.
* Structural variant and copy-number analysis.

---

## References

* EMBL-EBI Cancer Genomics and Transcriptomics Course
* GATK Best Practices
* Ensembl Variant Effect Predictor (VEP)
* BWA-MEM
* Samtools
* Mutect2 Documentation
