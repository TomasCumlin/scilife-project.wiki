## 1. Quality Check (and trimming) 

**Software:**    Fastqc 

**Code:**    file.fastqc.gz

    Input:   VAL-01_R1.fastq.gz, VAL-01_R2.fastq.gz

    Output:    fastqc.html 


**Software:**    Fastp 

**Code_name:**    fastp_QC_code.txt

    Input:    VAL-01_R1.fastq.gz, VAL-01_R2.fastq.gz

    Output:    fastp.html (and output.fq.gz)

***

## 2.  Alignment

**Software:**    BWA

**Code name:**    bwa_code.sh   

    Input:    VAL-01_R1.fastq.gz and  hg19.with.mt.fasta (reference)  

    Output:    sample.bam 


### 2.1   Mark duplicates
*A step needed for variant calling

**Software:** Picard

**Code name:** markduplicates_code.sh 

    Input: sample.bam  

    Output: marked_duplicates.bam, marked_dup_metrics.txt


### 2.2   Quality control of alignment
*Collecting metric before and after filtering of BAM-file 
*MultiQC used to interpret the outputs of Picard

**Software: **Picard “CollectHsMetrics” 

**Code name:** hsmetrics_duplicatemetrics_code.sh

    Input: sample.bam (and some additional files. See code)

    Output: hs_metrics.txt


**Software: **Picard “Collectdublicatemetrics” 

**Code name:** QC_picard_command.txt

    Input: marked_duplicates.bam

    Output: output.metrics.txt


**Software:** MultiQC

**Code name:** ? (multiqc_duplicatemetrics.R?, probably not)  

    Input: txt-files

    Output: multiqc_report.html


***

## 3.1   Plot number of substitutions
 
*Goal is to get a histogram and decide a threshold to filter the BAM-file


**Code name:** subst_count_2.py (previousely subst_counts.py and then histogram_counts_cumulative.py)

    Input: sample.bam

    Output: plot (.png) 

## 3.2   Plot number of mapqvalues

*Goal is to get a histogram and decide a threshold to filter the BAM-file

_Gets all mapq of each read from the BAM-file and immediately plot it. _

**Code name:** mapq_counts.py and mapq_counts_reverse.py

    Input: sample.bam

    Output: plots (.png) 

***
## 5.   trimming the bam file

**Code name:** trimbam.sh

    Input: sample.bam

    Output: trimmed bam-file



## 5.   Filter the bam file

### Based on substitutions: 

**Code name:** sam_test.py

    Input: sample.bam

    Output: text_file.txt


**Code name:**  filtersamreads.sh

    Input: marked_duplicates.bam

    Output: marked_duplicates_filtered.bam


### Based on mapq-values 

**Code:** filter_sam_mapq_2.sh (must include filter_sam_mapq.py)

* Remember to update variable within sh-script

    Input: sample.bam

    Output: filtered bam-file.


***

## 6.  Variant calling


Code name: vc_gatk4.sh

    **Input:** bam-file (filtered or unfiltered) 

   ** Output:** vcf-file


Code name: vc_check_updated (previousely vc_check.py)

    **Input: **vcf-file (filtered or unfiltered) and HD832_variants.txt

    **Output:** 3 txt-files with a list of detected variants, undetected variants and summary ratio. Plot with correlation between observed and expected.


*** 

## 7a.   Error profile 

**Software:** Mpileup 

_Instead of obtaining a heavy pileup-file, it plots immediately. _

**Code name:** pileup_plots_updated.py (same as pileup_plots.py also gives comparison plots). 
**Previous Code: **pileup_plots.py, mpileup_substitution_count_updated.py (mpileup and subst graphs), subst_context_updated.py (need pileup file as input and gives subst plots) and subst_neighbour_freq_ratio.py (gives neighbour graphs and transition/transversion ratio). 

    Input: marked_duplicates.bam

    Output: graphs(.png), txt-file with sorted subst (descending order) and print a string with transition/transversion ratio. 

***

## 7b   Error profile using fgbio 

**Software:** fgbio - ErrorRateByReadPosition

**Code name:** fgbio.sh 

    Input: marked_duplicates.bam

    Output: marked_duplicates.error_rate_by_read_position.txt
    Plotted with subst_plots.R


