# Lessons Learned

## Overview

This project was my first complete end-to-end somatic variant calling workflow, starting from raw FASTQ files and ending with biologically interpretable mutations.

Beyond learning individual tools, the project helped me understand how different stages of an NGS pipeline connect together and why each step is necessary for generating reliable biological conclusions.

---

# 1. Quality Control Is More Than a Formality

Before this project, I viewed FastQC and MultiQC primarily as routine preprocessing steps.

Through the workflow, I learned that quality control provides critical information about:

* Adapter contamination
* Base quality deterioration
* Sequence duplication
* GC content distribution
* Sequencing biases

I also learned the importance of comparing:

```text id="0afh8t"
Pre-trimming QC
vs
Post-trimming QC
```

to confirm that trimming actually improved data quality.

---

# 2. Trimming Directly Influences Downstream Analysis

Initially, trimming appeared to be a simple preprocessing task.

However, I learned that poor-quality bases and adapter contamination can negatively affect:

* Alignment accuracy
* Mapping quality
* Variant calling sensitivity

This highlighted why trimming is often considered a critical foundation for reliable downstream analyses.

---

# 3. Alignment Is the Foundation of Variant Calling

One of the most important realizations was:

```text id="77xvot"
Variant calling is only as good as the alignment.
```

During alignment, I learned:

* How BWA-MEM maps reads to a reference genome
* The purpose of read groups
* Why BAM sorting and indexing are required
* How alignment quality impacts variant discovery

The alignment stage transformed sequencing reads into genomic coordinates that could be biologically interpreted.

---

# 4. Understanding BAM Files Is Essential

Before this project, BAM files appeared to be intermediate outputs.

I learned that BAM files contain the core information required for:

* Coverage calculations
* Variant calling
* Read visualization
* Quality assessment

I also gained experience using:

```text id="1c8xrt"
samtools view
samtools stats
samtools flagstat
samtools idxstats
samtools quickcheck
```

to inspect and validate alignment data.

---

# 5. Variant Calling Is a Probabilistic Process

Initially, I assumed variant callers simply reported mutations.

Through Mutect2, I learned that variant calling is based on statistical evidence and probabilistic models.

Mutect2 evaluates:

* Read depth
* Base quality
* Mapping quality
* Strand support
* Tumor-normal comparisons

This helped me understand why raw variant calls require additional filtering.

---

# 6. Raw Variants Are Not Final Results

One of the most important lessons was:

```text id="dqlkz8"
Raw variants ≠ Final variants
```

Mutect2 initially reported:

```text id="k72k0u"
3205 candidate variants
```

After contamination-aware filtering:

```text id="thsgax"
2531 PASS variants
```

remained.

This demonstrated the importance of filtering and quality assessment before biological interpretation.

---

# 7. Contamination Matters

Before performing contamination estimation, I underestimated its importance.

This project showed how even small levels of contamination can influence:

* Variant allele frequencies
* Mutation confidence
* Filtering decisions

The measured contamination level:

```text id="mkv5lp"
0.26%
```

provided confidence in the quality of the tumor sample.

---

# 8. Annotation Creates Biological Meaning

One of the most rewarding moments of the workflow was annotation.

Before annotation:

```text id="2d0l8q"
chr7:140753336 A>T
```

was simply a genomic coordinate.

After annotation:

```text id="2vqqcv"
BRAF p.V600E
```

became a biologically meaningful finding.

This demonstrated how annotation transforms computational outputs into biological insight.

---

# 9. Not All Variants Are Equally Important

The project reinforced the importance of variant prioritization.

Among thousands of variants:

```text id="dl6pvw"
2531 PASS variants
```

only a small subset affected protein coding regions.

Particular attention was given to:

* Missense variants
* Stop-gained variants
* Known cancer genes

This helped focus interpretation on potentially relevant mutations.

---

# 10. BRAF V600E Connected Bioinformatics to Cancer Biology

The identification of:

```text id="czvm4y"
BRAF p.V600E
```

was the most significant biological finding of the project.

This mutation is:

* A known melanoma driver mutation
* Frequently observed in melanoma patients
* Associated with MAPK pathway activation
* Clinically actionable

Finding a well-characterized driver mutation provided a direct connection between computational analysis and cancer biology.

---

# 11. Troubleshooting Is a Core Bioinformatics Skill

A significant portion of the project involved resolving:

* File path issues
* Missing reference files
* Software dependency conflicts
* Annotation cache mismatches
* Environment management problems

I learned that successful bioinformatics analysis often depends as much on troubleshooting and reproducibility as it does on running software tools.

---

# 12. Reproducibility Is Critical

This project reinforced the importance of:

* Organized directory structures
* Version-controlled scripts
* Software documentation
* Environment management
* Detailed workflow records

Reproducibility ensures that analyses can be repeated, validated, and shared with others.

---

# Skills Strengthened

Through this project I strengthened practical experience in:

* Cancer Genomics
* NGS Data Analysis
* Somatic Variant Calling
* Linux Command Line
* Bash Scripting
* GATK Best Practices
* Variant Annotation
* Data Interpretation
* Workflow Development
* Scientific Troubleshooting

---

# Final Reflection

This project transformed my understanding of somatic variant analysis from a collection of independent tools into a complete analytical workflow.

More importantly, it demonstrated how sequencing data can be processed, validated, filtered, and interpreted to reveal biologically meaningful cancer-associated mutations such as BRAF p.V600E.

The experience provided both technical bioinformatics skills and a deeper appreciation for the challenges involved in generating reliable genomic insights.

