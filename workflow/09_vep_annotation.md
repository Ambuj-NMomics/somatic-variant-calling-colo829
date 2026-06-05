# 09. Variant Annotation with Ensembl VEP

## Objective

Determine the biological significance of high-confidence somatic variants by annotating their effects on genes, transcripts, and proteins.

While Mutect2 identifies genomic differences, it does not explain:

* Which gene is affected
* Whether a protein is altered
* Whether the mutation is likely important in cancer

Variant annotation bridges this gap.

---

## Why Annotation Matters

A variant such as:

```text id="z7m1lf"
chr7 140753336 A>T
```

has little biological meaning by itself.

After annotation:

```text id="1uv9o5"
BRAF p.V600E
missense_variant
```

the biological importance becomes clear.

---

## Tool

```text id="yyf0f5"
Ensembl Variant Effect Predictor (VEP)
Version 115
```

---

## Input File

PASS variants generated after filtering:

```text id="t1cw0m"
mutect2/COLO829.filtered.pass.vcf
```

---

## Reference Assembly

```text id="b5s9jw"
GRCh38
```

---

## Cache Installation

A matching VEP cache is required.

Cache used:

```text id="4wrsvv"
/media/ambuj/A/vep/homo_sapiens/115_GRCh38
```

---

## Run VEP

```bash id="5gpl7w"
mkdir -p annotation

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

## Important Parameters

| Parameter         | Description                 |
| ----------------- | --------------------------- |
| --cache           | Use local annotation cache  |
| --dir_cache       | Cache location              |
| --assembly        | Reference assembly          |
| --vcf             | Output VCF format           |
| --canonical       | Report canonical transcript |
| --force_overwrite | Overwrite existing output   |

---

## Output Files

```text id="8w1v98"
annotation/COLO829.vep.vcf
```

---

## Understanding VEP Output

Example:

```text id="w7zqzq"
CSQ=C|missense_variant|MODERATE|BRAF|...
```

Interpretation:

| Field            | Meaning           |
| ---------------- | ----------------- |
| C                | Alternate allele  |
| missense_variant | Amino acid change |
| MODERATE         | Predicted impact  |
| BRAF             | Affected gene     |

---

## Annotation Summary

### Total PASS Variants

```text id="1u4d7m"
2531
```

### Genes Affected

```text id="9r4lwe"
1063 genes
```

---

## Consequence Distribution

| Consequence             | Count |
| ----------------------- | ----- |
| Intron Variant          | 1487  |
| Intergenic Variant      | 718   |
| Upstream Gene Variant   | 119   |
| Downstream Gene Variant | 86    |
| Missense Variant        | 12    |
| Stop Gained             | 1     |

---

## Variant Classes

| Variant Type | Count |
| ------------ | ----- |
| SNV          | 2472  |
| Substitution | 42    |
| Deletion     | 9     |
| Insertion    | 8     |

---

## Protein-Altering Mutations

Several coding mutations were identified.

Examples:

```text id="v08nb8"
NPSR1
ANLN
ABCA13
GTF2I
EPHB4
ACHE
RELN
BRAF
TRBV23-1
```

These mutations alter protein sequences and may contribute to biological phenotypes.

---

## Key Biological Finding

### BRAF p.V600E

One of the most important variants identified was:

```text id="c2jnt8"
BRAF p.V600E
```

Genomic position:

```text id="y55vpi"
chr7:140753336
```

Variant:

```text id="c4yyxj"
A → T
```

Protein change:

```text id="qhstj6"
Valine (V)
↓
Glutamic Acid (E)
```

Resulting annotation:

```text id="7jvt0m"
BRAF p.V600E
```

---

## Biological Significance

BRAF V600E is:

* A well-characterized melanoma driver mutation
* A constitutive activator of the MAPK signaling pathway
* Frequently observed in melanoma
* Clinically actionable in multiple cancer types

This mutation is considered one of the strongest findings of this analysis.

---

## Additional High-Impact Findings

### Stop-Gained Mutation

VEP identified:

```text id="x93umz"
1 stop_gained variant
```

Stop-gained mutations introduce a premature stop codon and can lead to:

* Truncated proteins
* Loss of protein function
* Potential tumor suppressor inactivation

---

## Troubleshooting Encountered

Several issues were resolved during annotation:

### Cache Version Mismatch

Initial error:

```text id="18tz5l"
No cache found for homo_sapiens version 115
```

Resolution:

```text id="03qu5w"
Downloaded and configured
homo_sapiens_vep_115_GRCh38
```

---

### VEP Installation Compatibility

Earlier cache versions did not match the installed VEP release.

Final solution:

```text id="7pdjup"
VEP 115
+
Cache 115_GRCh38
```

---

## Files Generated

```text id="2zxwz9"
annotation/COLO829.vep.vcf
```

---

## Outcome

At the end of this stage:

✓ Functional annotation completed

✓ 2531 PASS variants annotated

✓ 1063 affected genes identified

✓ 12 missense variants detected

✓ 1 stop-gained mutation detected

✓ BRAF p.V600E discovered

✓ Somatic variant calling workflow completed successfully
