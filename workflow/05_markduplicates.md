# 05. Duplicate Marking

## Objective

Identify and mark duplicate reads generated during PCR amplification.

Duplicate reads do not represent independent DNA molecules and can artificially inflate evidence for a variant, leading to false-positive mutation calls.

Marking duplicates is a standard preprocessing step recommended by GATK Best Practices before somatic variant calling.

---

## Why Mark Duplicates?

During library preparation, some DNA fragments may be amplified multiple times by PCR.

As a result:

```text
Original DNA Fragment
        ↓
PCR Amplification
        ↓
Multiple Identical Reads
```

Without duplicate marking:

* Variant allele frequencies may be overestimated.
* Coverage may appear artificially high.
* False-positive variants may be introduced.

---

## Tool

```text
GATK MarkDuplicates
```

---

## Step 1: Mark Duplicates in Normal Sample

```bash
gatk MarkDuplicates \
-I alignment/COLO829BL.sorted.bam \
-O alignment/COLO829BL.markdup.bam \
-M alignment/COLO829BL.dup_metrics.txt
```

---

## Step 2: Mark Duplicates in Tumor Sample

```bash
gatk MarkDuplicates \
-I alignment/COLO829T.sorted.bam \
-O alignment/COLO829T.markdup.bam \
-M alignment/COLO829T.dup_metrics.txt
```

---

## Step 3: Index Duplicate-Marked BAM Files

### Normal Sample

```bash
samtools index alignment/COLO829BL.markdup.bam
```

### Tumor Sample

```bash
samtools index alignment/COLO829T.markdup.bam
```

Generated:

```text
COLO829BL.markdup.bam.bai
COLO829T.markdup.bam.bai
```

---

## Output Files

### BAM Files

```text
alignment/COLO829BL.markdup.bam
alignment/COLO829T.markdup.bam
```

### Index Files

```text
alignment/COLO829BL.markdup.bam.bai
alignment/COLO829T.markdup.bam.bai
```

### Metrics Files

```text
alignment/COLO829BL.dup_metrics.txt
alignment/COLO829T.dup_metrics.txt
```

---

## Verify BAM Integrity

Before variant calling, BAM files should be checked.

### Normal Sample

```bash
samtools quickcheck alignment/COLO829BL.markdup.bam
```

### Tumor Sample

```bash
samtools quickcheck alignment/COLO829T.markdup.bam
```

Check exit code:

```bash
echo $?
```

Expected:

```text
0
```

A return value of 0 indicates that the BAM file is valid.

---

## Verify BAM Index

```bash
samtools idxstats alignment/COLO829BL.markdup.bam | head

samtools idxstats alignment/COLO829T.markdup.bam | head
```

Example output:

```text
chr7    159345973   mapped_reads   unmapped_reads
```

This confirms that reads are indexed correctly and accessible by genomic position.

---

## Interpretation

Duplicate marking does not remove reads.

Instead, duplicate reads receive a flag in the BAM file:

```text
Duplicate = YES
```

Downstream tools such as Mutect2 recognize these flags and appropriately handle duplicate reads.

---

## Troubleshooting Encountered

During this project:

* BAM indexing was verified using samtools.
* BAM integrity was confirmed using samtools quickcheck.
* Read accessibility was validated using samtools idxstats.

These checks helped ensure that the files were ready for somatic variant calling.

---

## Outcome

At the end of this stage:

✓ Duplicate reads identified

✓ Duplicate-marked BAM files generated

✓ BAM files indexed

✓ BAM integrity verified

✓ Files prepared for GATK Mutect2 somatic variant calling
