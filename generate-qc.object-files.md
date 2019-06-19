## step 1: generate `qc.object` files for each cohort

This is done at each site. The `qc.object` files are shared centrally, but do not contain sensitive information. For more information on these files, see documentation as part of the [meffil](https://github.com/perishky/meffil/wiki) R package.
If you aim to harmonize your data with cohorts, which used a different array, you will need to generate one `qc.object` file each for common, epic and/or 450k probes. 

You will need an R script `normalization_step1.R`
In that script, you only need to adjust:

- your `setwd()`
- your `samplesheet` input to where the data is and
- the name of your cohort

Running the R script creates the following output files:

- `qc.objects.clean.>cgset<.>cohort<.Robj` 
- `qc-report.clean.>cgset<.>cohort<.html`

You need those for step 2.