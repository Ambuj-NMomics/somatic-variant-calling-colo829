# 07. Contamination Estimation

## Objective

Estimate the level of normal DNA contamination present in the tumor sample before final variant filtering.

Even small amounts of contamination can influence variant allele frequencies and introduce false-positive or false-negative mutation calls.

GATK recommends contamination estimation as part of the Mutect2 somatic variant calling workflow.

---

## Why Estimate Contamination?

During sample collection, preparation, or sequencing:

```text
Tumor DNA
    +
Normal DNA
    ↓
Mixed Signal
```

This contamination can:

* Reduce observed variant allele frequencies
* Mask true somatic mutations
* Generate misleading variant calls

Therefore contamination must be quantified before filtering.

---

## Tools

```text
GATK GetPileupSummaries
GATK CalculateContamination
```

---

## Reference Resource

Population SNP resource:

```text
1000G_phase1.snps.high_confidence.hg38.vcf.gz
```

This file contains common human variants used to estimate contamination levels.

---

## Step 1: Generate Pileup Summaries for Normal Sample

```bash
gatk GetPileupSummaries \
-I alignment/COLO829BL.markdup.bam \
-V /media/ambuj/A/D/E/references/1000G_phase1.snps.high_confidence.hg38.vcf.gz \
-L /media/ambuj/A/D/E/references/1000G_phase1.snps.high_confidence.hg38.vcf.gz \
-O mutect2/COLO829BL.pileups.table
```

---

## Step 2: Generate Pileup Summaries for Tumor Sample

```bash
gatk GetPileupSummaries \
-I alignment/COLO829T.markdup.bam \
-V /media/ambuj/A/D/E/references/1000G_phase1.snps.high_confidence.hg38.vcf.gz \
-L /media/ambuj/A/D/E/references/1000G_phase1.snps.high_confidence.hg38.vcf.gz \
-O mutect2/COLO829T.pileups.table
```

---

## Output Files

```text
mutect2/COLO829BL.pileups.table
mutect2/COLO829T.pileups.table
```

These files summarize allele counts at known population SNP positions.

---

## Step 3: Calculate Contamination

```bash
gatk CalculateContamination \
-I mutect2/COLO829T.pileups.table \
-matched mutect2/COLO829BL.pileups.table \
-O mutect2/contamination.table
```

---

## Output

```text
mutect2/contamination.table
```

Example:

```text
sample      contamination      error
COLO829T    0.00264616         0.00150709
```

---

## Results Obtained

| Metric         | Value    |
| -------------- | -------- |
| Sample         | COLO829T |
| Contamination  | 0.002646 |
| Error Estimate | 0.001507 |

---

## Interpretation

Contamination:

```text
0.002646
```

Equivalent to:

```text
0.2646%
```

This means:

```text
~99.74% of reads
belong to the correct sample
```

---

## Quality Assessment

Typical interpretation:

| Contamination | Assessment  |
| ------------- | ----------- |
| <1%           | Excellent   |
| 1–5%          | Acceptable  |
| >5%           | Concerning  |
| >10%          | Problematic |

Observed result:

```text
0.26%
```

Assessment:

```text
Excellent
```

The contamination level is extremely low and unlikely to significantly impact downstream variant calling.

---

## Why This Matters

Mutect2 uses contamination estimates during filtering.

Without contamination correction:

* False-positive variants may survive filtering
* Variant allele frequencies may be misinterpreted

With contamination correction:

* Improved specificity
* More reliable somatic variant calls
* Reduced sequencing artifacts

---

## Files Generated

```text
mutect2/COLO829BL.pileups.table

mutect2/COLO829T.pileups.table

mutect2/contamination.table
```

---

## Outcome

At the end of this stage:

✓ Tumor contamination estimated

✓ Contamination level quantified

✓ Low contamination confirmed (0.26%)

✓ Data prepared for Mutect2 filtering

✓ Ready for FilterMutectCalls
