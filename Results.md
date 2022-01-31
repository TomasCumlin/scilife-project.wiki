## Data 1
Data: Twist_DNA_ST

_It had no been trimmed pr pre-processed. Just created into a BAM-file with marked duplicated._

### QC-check
    
    Files:
    VAL-01_R1_fastqc.html
    VAL-01_R2_fastqc.html
    fastp.html

![](https://github.com/TomasCumlin/scilife-project/blob/main/data_1/fastp_Qscores.png)

### BAM-file QC-check
    
    Files:
    hs_metrics.txt
    marked_dup_metrics.txt
    multiqc_report_2.html

***

## Run 1

    BAM-file: "mark_duplicates.bam"
    BAMUtil: None
    Subst filtering: None
    Mapq filtering: None

### Variant Calling

    Files:
    unfiltered_bam.vcf
    vc_check_detected.txt
    vc_check_undetected.txt
    vc_check_summary.txt (100% got detected. 99% is an error in the code that's been fixed)

### Error Profile

    Files:
    counts_frequencies_prototype.txt
    counts_frequencies_prototype.txt
    trans_ratio_prototype.txt


    subst_freq.png

![](https://github.com/TomasCumlin/scilife-project/blob/main/run_1/subst_freq.png)


    top_subst.png

![](https://github.com/TomasCumlin/scilife-project/blob/main/run_1/top_subst.png)

    subst_neighbour_freq_*.png

![](https://github.com/TomasCumlin/scilife-project/blob/main/run_1/subst_neighbour_freq_0.png)

***


## Run 1, left 5

    folder: run_1_left_5
    BAM-file: "left_5.bam"
    BAMUtil: 5 bp from the left
    Subst filtering: None
    Mapq filtering: None

### Variant Calling

    Detected variants (%): 100.0 (#206)


### Error Profile


    subst_freq_left_5.png

![](https://github.com/TomasCumlin/scilife-project/blob/main/run_1_left_5/subst_freq_left_5.png)


    top_subst_left_5.png

![](https://github.com/TomasCumlin/scilife-project/blob/main/run_1_left_5/top_subst_%7Bbatch_name%7D.png)

***

## Run 1, right 5

    folder: run_1_right_5
    BAM-file: "right_5.bam"
    BAMUtil: 5 bp from the right
    Subst filtering: None
    Mapq filtering: None

### Variant Calling

    Detected variants (%): 100.0 (#206)


### Error Profile


    subst_freq_right_5.png

![](https://github.com/TomasCumlin/scilife-project/blob/main/run_1_right_5/subst_freq_right_5.png)


    top_subst_right_5.png

![](https://github.com/TomasCumlin/scilife-project/blob/main/run_1_right_5/top_subst_right_5.png)

***


## Run 1, left 5

    folder: run_1_left_5
    BAM-file: "left_5.bam"
    BAMUtil: 5 bp from the left
    Subst filtering: None
    Mapq filtering: None

### Variant Calling

    Detected variants (%): 100.0 (#206)


### Error Profile


    subst_freq_left_5.png

![](https://github.com/TomasCumlin/scilife-project/blob/main/run_1_left_5/subst_freq_left_5.png)


    top_subst_left_5.png

![](https://github.com/TomasCumlin/scilife-project/blob/main/run_1_left_5/top_subst_%7Bbatch_name%7D.png)

***

## Error Profile using fgbio ErrorRateByReadPosition

The substitution rates have been plotted at each read position. The rates are logged.

![](https://github.com/TomasCumlin/scilife-project/blob/main/test_data/graphs/read_1.jpeg)

![](https://github.com/TomasCumlin/scilife-project/blob/main/test_data/graphs/read_2.jpeg)

![](https://github.com/TomasCumlin/scilife-project/blob/main/test_data/graphs/reads.jpeg) 


**Obtained error rates from fgbio:**

a_to_c_error_rate: 
         1.683183
 
a_to_g_error_rate: 
         0.785186 

a_to_t_error_rate:
         0.534602 

c_to_a_error_rate:
         0.278096 

c_to_g_error_rate:
         0.220449 

c_to_t_error_rate:
         0.369438 

g_to_a_error_rate: 
         0.365036 

g_to_c_error_rate:
         0.260655 

g_to_t_error_rate:
          0.18402 

t_to_a_error_rate:
         0.228358 

t_to_c_error_rate:
         0.482691 

t_to_g_error_rate:
         0.317239 

**Substitution rate from mpileup and python**

![](https://github.com/TomasCumlin/scilife-project/blob/main/run_1/subst_freq.png)


***

## Error Profile using fgbio ErrorRateByReadPosition, trimmed 5 bp from the right.

The substitution rates have been plotted at each read position. The rates are logged.

![](https://github.com/TomasCumlin/scilife-project/blob/main/test_data/graphs/read_1_right_5.jpeg)

![](https://github.com/TomasCumlin/scilife-project/blob/main/test_data/graphs/read_2_right_5.jpeg)

![](https://github.com/TomasCumlin/scilife-project/blob/main/test_data/graphs/reads_right_5.jpeg)

### Comparison between untrimmed and trimmed bam_file

![](https://github.com/TomasCumlin/scilife-project/blob/main/test_data/graphs/reads_comparison.jpeg)

**Obtained error rates from fgbio:**

| Substutution type  | Untrimmed | Trimmed (5 from right) | Difference (%) |
|--------------------|-----------|------------------------|----------------|
| a_to_c_error_rate: | 1.683183  | 0.323655               | 80.771         |
| a_to_g_error_rate: | 0.785186  | 0.522538               | 33.450         |
| a_to_t_error_rate: | 0.534602  | 0.12932                | 75.810         |
| c_to_a_error_rate: | 0.278096  | 0.26831                | 3.519          |
| c_to_g_error_rate: | 0.220449  | 0.190588               | 13.546         |
| c_to_t_error_rate: | 0.369438  | 0.357808               | 3.148          |
| g_to_a_error_rate: | 0.365036  | 0.356374               | 2.373          |
| g_to_c_error_rate: | 0.260655  | 0.23005                | 11.742         |
| g_to_t_error_rate: | 0.18402   | 0.152918               | 16.901         |
| t_to_a_error_rate: | 0.228358  | 0.219392               | 3.926          |
| t_to_c_error_rate: | 0.482691  | 0.470028               | 2.623          |
| t_to_g_error_rate: | 0.317239  | 0.272612               | 14.067         |


***

## Run 1, right 20

    folder: run_1_right_20
    BAM-file: "right_20.bam"
    BAMUtil: 20 bp from the right
    Subst filtering: None
    Mapq filtering: None

### Variant Calling

    Detected variants (%): 100.0 (#206)


### Error Profile


    subst_freq_right_20.png

![](https://github.com/TomasCumlin/scilife-project/blob/main/run_1_right_20/subst_freq_right_20.png)


    top_subst_right_20.png

![](https://github.com/TomasCumlin/scilife-project/blob/main/run_1_right_20/top_subst_right_20.png)

***