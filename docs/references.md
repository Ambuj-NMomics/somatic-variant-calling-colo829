# References

## Dataset

### EMBL-EBI Cancer Genomics and Transcriptomics Course

The COLO829 melanoma tumor-normal paired dataset and workflow guidance used in this project were obtained from:

EMBL-European Bioinformatics Institute (EMBL-EBI)

https://www.ebi.ac.uk/training

---

## Reference Genome

### Genome Reference Consortium Human Build 38 (GRCh38)

Genome Reference Consortium.

Church DM, Schneider VA, Graves T, et al.

Toward a Reference Assembly of the Human Genome.

Genome Research. 2011.

https://www.ncbi.nlm.nih.gov/grc

---

## Quality Control

### FastQC

Andrews S.

FastQC: A Quality Control Tool for High Throughput Sequence Data.

Babraham Bioinformatics.

https://www.bioinformatics.babraham.ac.uk/projects/fastqc/

---

### MultiQC

Ewels P, Magnusson M, Lundin S, Käller M.

MultiQC: Summarize Analysis Results for Multiple Tools and Samples in a Single Report.

Bioinformatics. 2016;32(19):3047-3048.

doi:10.1093/bioinformatics/btw354

https://multiqc.info

---

## Read Trimming

### Trimmomatic

Bolger AM, Lohse M, Usadel B.

Trimmomatic: A Flexible Trimmer for Illumina Sequence Data.

Bioinformatics. 2014;30(15):2114-2120.

doi:10.1093/bioinformatics/btu170

https://github.com/usadellab/Trimmomatic

---

## Read Alignment

### BWA-MEM

Li H.

Aligning Sequence Reads, Clone Sequences and Assembly Contigs with BWA-MEM.

arXiv:1303.3997.

https://arxiv.org/abs/1303.3997

---

## BAM Processing

### SAMtools

Li H, Handsaker B, Wysoker A, et al.

The Sequence Alignment/Map Format and SAMtools.

Bioinformatics. 2009;25(16):2078-2079.

doi:10.1093/bioinformatics/btp352

https://www.htslib.org

---

## Variant Calling

### GATK

Van der Auwera GA, O'Connor BD.

Genomics in the Cloud.

O'Reilly Media; 2020.

https://gatk.broadinstitute.org

---

### Mutect2

Benjamin D, Sato T, Cibulskis K, et al.

Calling Somatic SNVs and Indels with Mutect2.

BioRxiv. 2019.

doi:10.1101/861054

https://gatk.broadinstitute.org

---

## Population Resources

### 1000 Genomes Project

The 1000 Genomes Project Consortium.

A Global Reference for Human Genetic Variation.

Nature. 2015;526:68-74.

doi:10.1038/nature15393

https://www.internationalgenome.org

---

## Variant Annotation

### Ensembl Variant Effect Predictor (VEP)

McLaren W, Gil L, Hunt SE, et al.

The Ensembl Variant Effect Predictor.

Genome Biology. 2016;17:122.

doi:10.1186/s13059-016-0974-4

https://www.ensembl.org/info/docs/tools/vep

---

## Cancer Biology

### BRAF V600E in Melanoma

Davies H, Bignell GR, Cox C, et al.

Mutations of the BRAF Gene in Human Cancer.

Nature. 2002;417:949-954.

doi:10.1038/nature00766

---

### MAPK Signaling Pathway

Dhillon AS, Hagan S, Rath O, Kolch W.

MAP Kinase Signalling Pathways in Cancer.

Oncogene. 2007;26:3279-3290.

doi:10.1038/sj.onc.1210421

---

## Best Practices

### GATK Best Practices

Van der Auwera GA, Carneiro MO, Hartl C, et al.

From FastQ Data to High Confidence Variant Calls: The Genome Analysis Toolkit Best Practices Pipeline.

Current Protocols in Bioinformatics. 2013.

doi:10.1002/0471250953.bi1110s43

https://gatk.broadinstitute.org

---

## Software Versions Used

| Software         | Version             |
| ---------------- | ------------------- |
| FastQC           | Project Environment |
| MultiQC          | Project Environment |
| Trimmomatic      | Project Environment |
| BWA              | 0.7.19              |
| SAMtools         | Project Environment |
| GATK             | 4.6.2.0             |
| VEP              | 115.2               |
| Reference Genome | GRCh38 chr7 subset  |

---

## Citation

If you use or adapt this workflow, please cite the original software authors, resource providers, and reference publications listed above.

This project was developed as a practical somatic variant calling workflow using the COLO829 melanoma training dataset and is intended for educational and portfolio purposes.
