# 01. Raw Read Quality Control

## Objective

Assess sequencing quality before preprocessing and identify potential issues such as:

* Adapter contamination
* Low-quality base calls
* Sequence duplication
* GC bias
* Overrepresented sequences

---

## Input Files

```text
COLO829BL.R1.fastq.gz
COLO829BL.R2.fastq.gz
COLO829T.R1.fastq.gz
COLO829T.R2.fastq.gz
```

---

## FastQC

```bash
mkdir -p qc/pre

fastqc \
COLO829BL.R1.fastq.gz \
COLO829BL.R2.fastq.gz \
COLO829T.R1.fastq.gz \
COLO829T.R2.fastq.gz \
-o qc/pre
```

---

## MultiQC

```bash
multiqc qc/pre -o qc/pre_multiqc
```

---

## Output

```text
qc/pre/*.html
qc/pre/*.zip
qc/pre_multiqc/multiqc_report.html
```

---

## Interpretation

Metrics evaluated:

* Per base sequence quality
* Per sequence quality scores
* GC content
* Sequence duplication levels
* Adapter content
* Overrepresented sequences

These results establish the baseline quality before trimming.
