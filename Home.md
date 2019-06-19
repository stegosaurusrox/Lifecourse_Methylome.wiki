Welcome to the Lifecourse_Methylome wiki!

## 1) Harmonization

To achieve harmonization without sharing individual level data, we used the meffil R package.

+ [step 1](https://github.com/stegosaurusrox/Lifecourse_Methylome/wiki/1.-generate-qc.object-files): generate `qc.object` files for each cohort
+ step 2: merge `qc.object` files, quantile normalize together, send `norm.object` files back
+ step 3: use `qc.object` files to normalize samples

## 2) extract CpG-specific summary statistics
