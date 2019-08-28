Welcome to the Lifecourse_Methylome wiki!

## 1) Harmonization

To achieve harmonization without sharing individual level data, we used the meffil R package.

+ [1: generate `qc.object` files for each cohort](https://github.com/stegosaurusrox/Lifecourse_Methylome/wiki/1.-generate-qc.object-files)
+ [2: merge `qc.object` files, quantile normalize together, send `norm.object` files back](https://github.com/stegosaurusrox/Lifecourse_Methylome/wiki/2.-merge-qc.object-files)
+ [3: use `norm.object` files to normalize samples](https://github.com/stegosaurusrox/Lifecourse_Methylome/wiki/3.-normalize-samples)

## 2) extract CpG-specific summary statistics

To extract summary stats per CpG, we used this [script](https://github.com/stegosaurusrox/Lifecourse_Methylome/blob/master/basicstats.R).