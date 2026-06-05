# 04. Alignment Quality Assessment

## Objective

Evaluate alignment quality to ensure reads have been mapped correctly and are suitable for downstream somatic variant calling.

Poor alignment quality can lead to:

* False-positive variants
* Missed mutations
* Biased coverage estimates
* Incorrect biological interpretation

---

## Tools

```text
samtools flagstat
samtools stats
```

---

## Step 1: Generate Alignment Statistics

### Normal Sample

```bash
samtools stats alignment/COLO829BL.sorted.bam \
> alignment/COLO829BL.stats.txt
```

### Tumor Sample

```bash
samtools stats alignment/COLO829T.sorted.bam \
> alignment/COLO829T.stats.txt
```

---

## Step 2: Generate Flagstat Summary

### Normal Sample

```bash
samtools flagstat alignment/COLO829BL.sorted.bam \
> alignment/COLO829BL.flagstat.txt
```

### Tumor Sample

```bash
samtools flagstat alignment/COLO829T.sorted.bam \
> alignment/COLO829T.flagstat.txt
```

---

## Important Metrics

### Total Reads

Represents the total number of aligned reads available for analysis.

Higher sequencing depth generally improves variant detection sensitivity.

---

### Mapped Reads

Measures how many reads successfully aligned to the reference genome.

Formula:

```text
Mapped Reads / Total Reads × 100
```

Desired:

```text
>95%
```

---

### Properly Paired Reads

Indicates whether paired-end reads align in expected orientation and distance.

Desired:

```text
>90%
```

---

### Secondary Alignments

Reads that map to multiple locations.

Lower values are generally preferred.

---

### Duplicate Reads

PCR amplification artifacts that can bias variant calling.

Duplicates will be addressed in the next step using GATK MarkDuplicates.

---

## Results Obtained

### Normal Sample (COLO829BL)

| Metric                | Result |
| --------------------- | ------ |
| Mapping Rate          | ~100%  |
| Properly Paired Reads | ~99.8% |

### Tumor Sample (COLO829T)

| Metric                | Result |
| --------------------- | ------ |
| Mapping Rate          | ~100%  |
| Properly Paired Reads | ~99.8% |

---

## Interpretation

The alignment metrics indicate:

✓ Excellent mapping performance

✓ Nearly all reads successfully aligned to the reference genome

✓ Very high proper pairing rates

✓ Suitable BAM files for downstream variant calling

These results suggest that the trimming and alignment steps were successful.

---

## Example Inspection

BAM files can be inspected directly:

### Normal Sample

```bash
samtools view -h alignment/COLO829BL.sorted.bam | less -S
```

### Tumor Sample

```bash
samtools view -h alignment/COLO829T.sorted.bam | less -S
```

This allows manual inspection of:

* Read names
* Mapping positions
* CIGAR strings
* Mapping quality
* Read group information

---

## Output Files

```text
alignment/COLO829BL.stats.txt
alignment/COLO829T.stats.txt

alignment/COLO829BL.flagstat.txt
alignment/COLO829T.flagstat.txt
```

---

## Outcome

At the end of this stage:

✓ Alignment quality verified

✓ Mapping statistics generated

✓ Proper pairing confirmed

✓ BAM files validated for downstream processing

✓ Ready for duplicate marking using GATK MarkDuplicates
