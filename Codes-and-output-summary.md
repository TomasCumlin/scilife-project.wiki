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

_a) Gets all counts from all reads (with MD-tag) from the BAM-file and add it in a txt-file. _
**Code name:** subst_counts.py

    Input: sample.bam

    Output: counter_file.txt 

_b) Plotting the counts._
**Code name:** histogram_counts_cumulative.py

    Input: counter_file.txt 

    Output: plot (to be modified so it saves as .png) 

## 3.1   Plot number of mapqvalues

(plot distribution of values (look at subst_counts.py and histogram_counts_cumulative.py) -> decide a threshold)
get txt-file with read-names to remove (look at sam_test.py)
filter the reads (looks at filtersamreads.sh) 
Multiqc check 


#   Plot number of mapq 
Goal is to get a histogram and decide a threshold to filter the BAM-file

Code name: mapq_count.py, mapq_count_reverse.py

    Input: sample.bam

    Output: histograms 


***

## 4.   Filter the bam file

### Based on substitutions: 

Code name: sam_test.py

    Input: sample.bam

    Output: text_file.txt


Code name: filtersamreads.sh

    Input: marked_duplicates.bam

    Output: marked_duplicates_filtered.bam




#   Filter bam-file based on mapq-values 

Code: filter_sam_mapq.py (then use filtersamreads.sh) -> to be merged

    Input: sample.bam

    Output: txt-file with qnames which should be removed. 


***

## 7.  Variant calling


Code name: vc_gatk4.sh

    Input: bam-file (filtered or unfiltered) 

    Output: vcf-file


Code name: vc_check.py

    Input: vcf-file (filtered or unfiltered) and HD832_variants.txt

    Output: 3 txt-files with a list of detected variants, undetected variants and summary ratio. 


*** 

## 8.   Error profile 

Software: Mpileup 
Instead of obtaining a heavy pileup-file, it plots immediately. 

Code name: mpileup_substitution_count_updated.py AND subst_context_updated.py

note: First code does the pileup process but the updated plotting is in the other code. I.e. these two need to be merged. 

    Input: marked_duplicates.bam

    Output: graphs (.png)

 
Code name: subst_neighbour_freq_ratio.py

note: gives plots of substituents and their neighbors (context) and a txt-file with transition/transversion ratio 

    Input: pileup-file… 

    Output: .png and txt-file. 
