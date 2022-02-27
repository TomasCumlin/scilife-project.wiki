# Log book

### 2021-12-14
* Created python script which obtains substitution counts from a pileup-file and plots it. Latest version is called: "pileup_counting_plotting_basic.py"

### 2021-12-15
* Developed "pileup_counting_plotting_basic.py" to "mpileup_substitution_count_updated.py". The python file runs Samtool's mpileup and the substitutions are counted in the output of mpileup without creating a pileup-file. Final output is 5 graphs illustrating number and frequencies of substitution types.

### 2021-12-27
* Completed python script which greps knowns variants in the obtained VCF-file. Python script is called vc_check.py. Outputs are txt-files with detected variants that were in the VCF, variants that were not and a summary stats.  

### 2021-12-28
* Added updated python-scipts that plots context-dependent substitutions. It is called subst_context_updated.py.
* Added accurate graphs in the graph folder that show context-dependent substitutions. 

### 2021-12-30
* Script called subst_neghbours.py created. Will plot all possible subst and their neghbours. Only creates plots and for the counts. I.e. no freq. 

![](https://github.com/TomasCumlin/scilife-project/blob/main/test_data/graphs/subst_neighbour_0.png)

### 2022-01-01
* Subst_neghbours.py modified and re-named to subst_neghbours_freq.py which also gives the frequencies and not just the counts of substitution scenarios. Currently, it prints graphs, but function within script gives two lits of dicts with counts and frequencies.

![](https://github.com/TomasCumlin/scilife-project/blob/main/test_data/graphs/subst_neighbour_freq_2.png)

### 2022-01-02
* subst_neighbour_freq_ratio.py added. It's the same as subst_neghbours_freq.py but also prints out the transition/transversion ratio. 
* Results of the test data was: 0.8563688841451486 (counts) and 0.8650582055098099 (frequency)

### 2022-01-02
* Created scripts that can visualise and filter BAM-files based on mapq-values. mapq_count.py, mapq_count_reverse.py creates histograms of mapq. filter_sam_mapq.py gives a txt-file with qnames that has a mapq above a certain threshold. Then a modified version of filtersamreads.sh can be used to remove the from the bam-file.
* filter_sam_mapq.py  should be merged with filtersamreads.sh so it's done in one step.

### 2022-01-04
* merged the codes  mpileup_substitution_count_updated.py, subst_context_updated.py and subst_neighbour_freq_ratio.py into one code called pileup_plots.py. 
* The code will create a python list with pileup-values (no pileup-file is created) and directly creates plots (substitiions and subst with neghbours) and the transition/transversion frequency. 

### 2022-01-13
* vc_check.py corrected so summary text-file prints the correct output. 

### 2022-01-15
* pileup_plots.py updated so it now prints txt-files with subst counts and subst freq and transi/transv ratios.

### 2022-01-19
* Obtained error rates using fgbio ErrorRateByReadPosition (script: fgbio.sh).
* Plotted error rates with R-script subst_plots.R

### 2022-01-21
* Fgbio and mpileup give different results. Changed fbio setting min-base quality to 13 and got identical results to when fgbio uses default (0).
* Tried mpileup where Q is set to 0. Included more reads in results but distribution was the same to when mpileup has Q at its default (13). 


### 2022-02-26
* Filtered reads where mapq was 40 or lower.

### 2022-02-27
* Should correlation between expected and observed variants be meassured using R2 (Coefficient of determination) or r2 (Pearson's Coefficient along with its p-value)? Code vc_check_updated create both alternatives, but has not been run on all vcf batches yet.