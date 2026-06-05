# 02. Read Trimming

## Objective

Remove adapter contamination and low-quality bases to improve alignment accuracy and downstream variant calling.

---

## Tool

```text id="s8twb0"
Trimmomatic
```

---

## Adapter File

```text id="kt9j3i"
reference/adapters.fa
```

---

## Normal Sample

```bash id="5bvlm6"
trimmomatic PE -phred33 \
COLO829BL.R1.fastq.gz COLO829BL.R2.fastq.gz \
trimmed/COLO829BL.R1.fastq.gz trimmed/COLO829BL.U.R1.fastq.gz \
trimmed/COLO829BL.R2.fastq.gz trimmed/COLO829BL.U.R2.fastq.gz \
ILLUMINACLIP:reference/adapters.fa:2:30:10 \
LEADING:3 TRAILING:3 SLIDINGWINDOW:4:20 MINLEN:36
```

---

## Tumor Sample

```bash id="1h9lt5"
trimmomatic PE -phred33 \
COLO829T.R1.fastq.gz COLO829T.R2.fastq.gz \
trimmed/COLO829T.R1.fastq.gz trimmed/COLO829T.U.R1.fastq.gz \
trimmed/COLO829T.R2.fastq.gz trimmed/COLO829T.U.R2.fastq.gz \
ILLUMINACLIP:reference/adapters.fa:2:30:10 \
LEADING:3 TRAILING:3 SLIDINGWINDOW:4:20 MINLEN:36
```

---

## Parameters

| Parameter          | Meaning                             |
| ------------------ | ----------------------------------- |
| ILLUMINACLIP       | Adapter removal                     |
| LEADING:3          | Remove low-quality bases from start |
| TRAILING:3         | Remove low-quality bases from end   |
| SLIDINGWINDOW:4:20 | Dynamic quality trimming            |
| MINLEN:36          | Remove short reads                  |

---

## Output Files

### Paired Reads

```text id="z6ntcm"
COLO829BL.R1.fastq.gz
COLO829BL.R2.fastq.gz

COLO829T.R1.fastq.gz
COLO829T.R2.fastq.gz
```

### Unpaired Reads

```text id="njlwm4"
COLO829BL.U.R1.fastq.gz
COLO829BL.U.R2.fastq.gz

COLO829T.U.R1.fastq.gz
COLO829T.U.R2.fastq.gz
```

---

## Notes

Only paired reads were used for downstream alignment and somatic variant calling.

Unpaired reads were retained for record keeping but excluded from subsequent analysis.
