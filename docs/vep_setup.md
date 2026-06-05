# VEP Setup

## VEP Version

```text id="d2dqvm"
Ensembl VEP 115
```

---

## Cache Download

Downloaded cache:

```text id="4pmk5v"
homo_sapiens_vep_115_GRCh38.tar.gz
```

Extract:

```bash id="wq7jvg"
mkdir -p /media/ambuj/A/vep

tar -xzf homo_sapiens_vep_115_GRCh38.tar.gz \
-C /media/ambuj/A/vep
```

Expected structure:

```text id="fvr61r"
/media/ambuj/A/vep/
└── homo_sapiens/
    └── 115_GRCh38/
```

---

## Verify Installation

Activate environment:

```bash id="cqmt8g"
conda activate vep115
```

Check version:

```bash id="miyrbq"
vep
```

Expected:

```text id="v6d7p0"
ensembl-vep : 115.2
```

---

## Run Annotation

```bash id="vnp26w"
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

## Common Error

```text id="x57b9h"
ERROR: No cache found for homo_sapiens version 115
```

Cause:

```text id="xg9i8o"
Cache version and VEP version do not match.
```

Solution:

```text id="ih2udq"
Use VEP 115 with cache 115_GRCh38.
```
