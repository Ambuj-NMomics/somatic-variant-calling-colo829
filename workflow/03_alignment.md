# 03. Read Alignment and BAM Processing

## Objective

Map high-quality paired-end reads to the human reference genome (GRCh38 chromosome 7 subset) and generate sorted, indexed BAM files suitable for downstream variant calling.

---

## Why Alignment?

Sequencing machines produce short DNA fragments (reads). To identify mutations, each read must first be mapped back to its genomic location on the reference genome.

Alignment enables:

* Identification of genomic coordinates
* Detection of sequence differences
* Variant calling
* Coverage estimation
* Visualization in genome browsers

---

## Reference Genome

Reference used:

```text
reference/chr7.fa
```

Training dataset:

```text
GRCh38 chromosome 7 subset
```

---

## Step 1: Build BWA Index

Before alignment, the reference genome must be indexed.

```bash
bwa index reference/chr7.fa
```

Generated files:

```text
chr7.fa.amb
chr7.fa.ann
chr7.fa.bwt
chr7.fa.pac
chr7.fa.sa
```

These files allow BWA to rapidly search the reference during alignment.

---

## Step 2: Create Output Directory

```bash
mkdir -p alignment
```

---

## Step 3: Align Normal Sample

```bash
bwa mem -t 4 \
-R '@RG\tID:COLO829\tSM:COLO829BL\tLB:COLO829\tPL:ILLUMINA' \
reference/chr7.fa \
trimmed/COLO829BL.R1.fastq.gz \
trimmed/COLO829BL.R2.fastq.gz \
> alignment/COLO829BL.sam
```

---

## Step 4: Align Tumor Sample

```bash
bwa mem -t 4 \
-R '@RG\tID:COLO829\tSM:COLO829T\tLB:COLO829\tPL:ILLUMINA' \
reference/chr7.fa \
trimmed/COLO829T.R1.fastq.gz \
trimmed/COLO829T.R2.fastq.gz \
> alignment/COLO829T.sam
```

---

## Read Group Information

The Read Group (RG) field is required by GATK.

| Field | Description         |
| ----- | ------------------- |
| ID    | Run identifier      |
| SM    | Sample name         |
| LB    | Library             |
| PL    | Sequencing platform |

Example:

```text
ID=COLO829
SM=COLO829T
LB=COLO829
PL=ILLUMINA
```

---

## Step 5: Convert SAM to BAM

SAM files are text-based and very large.

BAM files are compressed binary versions.

### Normal

```bash
samtools view -bS alignment/COLO829BL.sam \
> alignment/COLO829BL.bam
```

### Tumor

```bash
samtools view -bS alignment/COLO829T.sam \
> alignment/COLO829T.bam
```

---

## Step 6: Sort BAM Files

Sorting arranges alignments by genomic coordinates.

### Normal

```bash
samtools sort \
alignment/COLO829BL.bam \
-o alignment/COLO829BL.sorted.bam
```

### Tumor

```bash
samtools sort \
alignment/COLO829T.bam \
-o alignment/COLO829T.sorted.bam
```

---

## Step 7: Index BAM Files

Indexing enables random access to genomic regions.

### Normal

```bash
samtools index alignment/COLO829BL.sorted.bam
```

### Tumor

```bash
samtools index alignment/COLO829T.sorted.bam
```

Generated:

```text
COLO829BL.sorted.bam.bai
COLO829T.sorted.bam.bai
```

---

## Alignment Outputs

### SAM Files

```text
alignment/COLO829BL.sam
alignment/COLO829T.sam
```

### BAM Files

```text
alignment/COLO829BL.bam
alignment/COLO829T.bam
```

### Sorted BAM Files

```text
alignment/COLO829BL.sorted.bam
alignment/COLO829T.sorted.bam
```

### BAM Indexes

```text
alignment/COLO829BL.sorted.bam.bai
alignment/COLO829T.sorted.bam.bai
```

---

## Notes

Several troubleshooting issues were encountered during this stage:

* Incorrect FASTQ file paths
* Missing output directories
* SAM-to-BAM conversion syntax errors

These were resolved by verifying file locations, creating required directories, and using the correct samtools commands.

---

## Outcome

At the end of this stage:

✓ Reads successfully aligned to the reference genome

✓ BAM files generated

✓ BAM files sorted and indexed

✓ Data ready for alignment quality assessment and duplicate marking
