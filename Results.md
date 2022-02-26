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

| Substutution type  | Difference, Untrimmed | Difference, Trimmed (5 from right) | Difference (%) |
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

| Location  | Untrimmed | right_20 | Absolute difference |
|-----------|-----------|----------|---------------------|
| 11181327  | 3.44828   | 3.44828  | 0.000               |
| 11190646  | 3.22581   | 2.7027   | 0.523               |
| 11254597  | 12.45791  | 11.2628  | 1.195               |
| 27056285  | 4.57516   | 3.8961   | 0.679               |
| 27100181  | 15.38462  | 14.58333 | 0.801               |
| 46738433  | 8.55263   | 8.91089  | 0.358               |
| 65310489  | 5.12129   | 7.73481  | 2.614               |
| 65312342  | 8.84354   | 10.34483 | 1.501               |
| 1.15E+08  | 16.66667  | 16.66667 | 0.000               |
| 1.2E+08   | 1.59574   | 0.53763  | 1.058               |
| 1.2E+08   | 3.80623   | 3.09278  | 0.713               |
| 1.21E+08  | 18.26923  | 16.04938 | 2.220               |
| 1.21E+08  | 19.39547  | 19.39547 | 0.000               |
| 1.57E+08  | 0.86207   | 0.64795  | 0.214               |
| 1.57E+08  | 5.15464   | 4.95868  | 0.196               |
| 1.57E+08  | 0.70922   | 1.08303  | 0.374               |
| 1.57E+08  | 8.97436   | 9.44206  | 0.468               |
| 1.63E+08  | 14.96599  | 14.96599 | 0.000               |
| 25469502  | 25.28736  | 25.71429 | 0.427               |
| 29416326  | 10.03236  | 9.67742  | 0.355               |
| 29416366  | 1.36452   | 1.32827  | 0.036               |
| 29416615  | 6.75241   | 5.53746  | 1.215               |


### Error Profile


    subst_freq_right_20.png

![](https://github.com/TomasCumlin/scilife-project/blob/main/run_1_right_20/subst_freq_right_20.png)


    top_subst_right_20.png

![](https://github.com/TomasCumlin/scilife-project/blob/main/run_1_right_20/top_subst_right_20.png)

Transition/transversion ratio: 0.8612 (untrimmed: 0.8651) 

***

## Run 1, fastq tails trimmed, 20 bp 

_Tails of read 1 and read 2 have been trimmed with fastp, 20 bp._

    folder: run_1_trimmed_tail_20

### Variant Calling

Detected variants: 100 % (206)

_Differences in expected and observed abundance of certain variants._


| Location  | Untrimmed | right_20 | tail_20  | right_20, tail_20, difference |
|-----------|-----------|----------|----------|-------------------------------|
| 11181327  | 3.44828   | 3.44828  | 3.44828  | 0.000                         |
| 11190646  | 3.22581   | 2.7027   | 2.7027   | 0.000                         |
| 11254597  | 12.45791  | 11.2628  | 11.56463 | 0.302                         |
| 27056285  | 4.57516   | 3.8961   | 4.23453  | 0.338                         |
| 27100181  | 15.38462  | 14.58333 | 15.38462 | 0.801                         |
| 46738433  | 8.55263   | 8.91089  | 9.63455  | 0.724                         |
| 65310489  | 5.12129   | 7.73481  | 8.33333  | 0.599                         |
| 65312342  | 8.84354   | 10.34483 | 9.58904  | 0.756                         |
| 1.15E+08  | 16.66667  | 16.66667 | 12.62136 | 4.045                         |
| 1.2E+08   | 1.59574   | 0.53763  | 0.80429  | 0.267                         |
| 1.2E+08   | 3.80623   | 3.09278  | 3.80623  | 0.713                         |
| 1.21E+08  | 18.26923  | 16.04938 | 17.07317 | 1.024                         |
| 1.21E+08  | 19.39547  | 19.39547 | 17.52577 | 1.870                         |
| 1.57E+08  | 0.86207   | 0.64795  | 0.86207  | 0.214                         |
| 1.57E+08  | 5.15464   | 4.95868  | 4.7619   | 0.197                         |
| 1.57E+08  | 0.70922   | 1.08303  | 0.35587  | 0.727                         |
| 1.57E+08  | 8.97436   | 9.44206  | 9.44206  | 0.000                         |
| 1.63E+08  | 14.96599  | 14.96599 | 14.67577 | 0.290                         |
| 25469502  | 25.28736  | 25.71429 | 25.71429 | 0.000                         |
| 29416326  | 10.03236  | 9.67742  | 9.67742  | 0.000                         |
| 29416366  | 1.36452   | 1.32827  | 1.88679  | 0.559                         |
| 29416615  | 6.75241   | 5.53746  | 6.45161  | 0.914                         |


### Frequencies 

| Trimmed, 20 right | Trimmed, 20 tail| 
|-----------|-----------|
| ![](https://github.com/TomasCumlin/scilife-project/blob/main/run_1_right_20/subst_count_right_20.png) | ![](https://github.com/TomasCumlin/scilife-project/blob/main/run_1_trimmed_tail_20/subst_count_tail20.png)  | 
| ![](https://github.com/TomasCumlin/scilife-project/blob/main/run_1_right_20/subst_freq_right_20.png)  | ![](https://github.com/TomasCumlin/scilife-project/blob/main/run_1_trimmed_tail_20/subst_freq_tail20.png)   | 


***


## Run 1, pfast trimming settings

### Subst counts

| Untrimmed  |  Trimmed both, 5bp |
|---|---|
| ![](https://github.com/TomasCumlin/scilife-project/blob/main/run_1_untrimmed/subst_count_untrimmed.png)  | ![](https://github.com/TomasCumlin/scilife-project/blob/main/run_1_trimmed_both_5/subst_count_both_5.png)  |
| ![](https://github.com/TomasCumlin/scilife-project/blob/main/run_1_trimmed_front_5/subst_count_front_5.png)  | ![](https://github.com/TomasCumlin/scilife-project/blob/main/run_1_trimming_tail_5/subst_count_tail_5.png)  |
|  **Trimmed front, 5bp** | **Trimmed tail, 5bp**  |



### Subst freq

| Untrimmed  |  Trimmed both, 5bp |
|---|---|
| ![](https://github.com/TomasCumlin/scilife-project/blob/main/run_1_untrimmed/subst_freq_untrimmed.png)  | ![](https://github.com/TomasCumlin/scilife-project/blob/main/run_1_trimmed_both_5/subst_freq_both_5.png)  |
| ![](https://github.com/TomasCumlin/scilife-project/blob/main/run_1_trimmed_front_5/subst_freq_front_5.png) | ![](https://github.com/TomasCumlin/scilife-project/blob/main/run_1_trimming_tail_5/subst_freq_tail_5.png) |
|  **Trimmed front, 5bp** | **Trimmed tail, 5bp**  |


### Top substitution types

**Untrimmed**
![](https://github.com/TomasCumlin/scilife-project/blob/main/run_1_untrimmed/top_subst_untrimmed.png)

**Trimmed both, 5bp**
![](https://github.com/TomasCumlin/scilife-project/blob/main/run_1_trimmed_both_5/top_subst_both_5.png)

**Trimmed front, 5bp**
![](https://github.com/TomasCumlin/scilife-project/blob/main/run_1_trimmed_front_5/top_subst_front_5.png)

**Trimmed tail, 5bp**
![](https://github.com/TomasCumlin/scilife-project/blob/main/run_1_trimming_tail_5/top_subst_tail_5.png)


### Transition/Tranversion ratio

| Untrimmed  |  Trimmed both, 5bp |
|---|---|
| 0.7476962788920678  | 0.8718701958499261 |
| 0.7622800851317078 | 0.8572438307686426 |
|  **Trimmed front, 5bp** | **Trimmed tail, 5bp**  |

### Quality Scores of read1

| Untrimmed  |  Trimmed both, 5bp |
|---|---|
| ![](https://github.com/TomasCumlin/scilife-project/blob/main/run_1_untrimmed/QS_untrimmed_read1.png)  | ![](https://github.com/TomasCumlin/scilife-project/blob/main/run_1_trimmed_both_5/QS_both5_read1.png)|
| ![](https://github.com/TomasCumlin/scilife-project/blob/main/run_1_trimmed_front_5/QS_front5_read1.png)| ![](https://github.com/TomasCumlin/scilife-project/blob/main/run_1_trimming_tail_5/QS_tail5_read1.png) |
|  **Trimmed front, 5bp** | **Trimmed tail, 5bp**  |


# Run 1, untrimmed, trimmed 5bp tail, filtered substitutions 

### Substitution Frequencies 


| Untrimmed and Unfiltered | Trimmed 5bp from tail    |
|--------------------------|--------------------------|
|  ![](https://github.com/TomasCumlin/scilife-project/blob/main/run_1_untrimmed/subst_freq_untrimmed.png)  |  ![](https://github.com/TomasCumlin/scilife-project/blob/main/run_1_trimming_tail_5/subst_freq_tail_5.png)  |
| **Untrimmed_Filtered_8** | **Untrimmed_Filtered_8** |
|        ![](https://github.com/TomasCumlin/scilife-project/blob/main/comparison_filtering/comparison_freq_Filtered_8.png)               |             ![](https://github.com/TomasCumlin/scilife-project/blob/main/run_2_untrimmed_filter_8/subst_freq_filtered_8.png)             |
| **Untrimmed_Filtered_5** | **Untrimmed_Filtered_5** |
|           ![](https://github.com/TomasCumlin/scilife-project/blob/main/comparison_filtering/comparison_freq_Filtered_5.png)               |            ![](https://github.com/TomasCumlin/scilife-project/blob/main/run_2_untrimmed_filter_5/subst_freq_filtered_5.png)              |
| **Tail_5_Filtered_8**    | **Tail_5_Filtered_8**    |
|             ![](https://github.com/TomasCumlin/scilife-project/blob/main/comparison_filtering/comparison_freq_Tail_5_Filtered_8.png)             |            ![](https://github.com/TomasCumlin/scilife-project/blob/main/run_2_tail_5_filter_8/subst_freq_tail_5_filtered_8.png)              |
| **Tail_5_Filtered_5**    | **Tail_5_Filtered_5**    |
|             ![](https://github.com/TomasCumlin/scilife-project/blob/main/comparison_filtering/comparison_freq_Tail_5_Filtered_5.png)           |              ![](https://github.com/TomasCumlin/scilife-project/blob/main/run_2_tail_5_filter_5/subst_freq_tail_5_filtered_5.png)            |
| **MapQ_0**    | **Mapq_0**    |
|          ![](https://github.com/TomasCumlin/scilife-project/blob/main/comparison_filtering/comparison_freq_mapq_0.png)           |      ![](https://github.com/TomasCumlin/scilife-project/blob/main/run_1_mapq_0/subst_freq_mapq_0.png)             |



### Substitution Counts 

| Untrimmed and Unfiltered | Trimmed 5bp from tail    |
|--------------------------|--------------------------|
| ![](https://github.com/TomasCumlin/scilife-project/blob/main/run_1_untrimmed/subst_count_untrimmed.png) |  ![](https://github.com/TomasCumlin/scilife-project/blob/main/run_1_trimming_tail_5/subst_count_tail_5.png)    |
| **Untrimmed_Filtered_8** | **Untrimmed_Filtered_8** |
|  ![](https://github.com/TomasCumlin/scilife-project/blob/main/comparison_filtering/comparison_count_Filtered_8.png)   |             ![](https://github.com/TomasCumlin/scilife-project/blob/main/run_2_untrimmed_filter_8/subst_count_filtered_8.png)             |
| **Untrimmed_Filtered_5** | **Untrimmed_Filtered_5** |
|            ![](https://github.com/TomasCumlin/scilife-project/blob/main/comparison_filtering/comparison_count_Filtered_5.png)              |             ![](https://github.com/TomasCumlin/scilife-project/blob/main/run_2_untrimmed_filter_5/subst_count_filtered_5.png)             |
| **Tail_5_Filtered_8**    | **Tail_5_Filtered_8**    |
|            ![](https://github.com/TomasCumlin/scilife-project/blob/main/comparison_filtering/comparison_count_Tail_5_Filtered_8.png)              |            ![](https://github.com/TomasCumlin/scilife-project/blob/main/run_2_tail_5_filter_8/subst_count_tail_5_filtered_8.png)              |
| **Tail_5_Filtered_5**    | **Tail_5_Filtered_5**    |
|           ![](https://github.com/TomasCumlin/scilife-project/blob/main/comparison_filtering/comparison_count_Tail_5_Filtered_5.png)               |            ![](https://github.com/TomasCumlin/scilife-project/blob/main/run_2_tail_5_filter_5/subst_count_tail_5_filtered_5.png)              |
| **MapQ_0**    | **Mapq_0**    |
|             ![](https://github.com/TomasCumlin/scilife-project/blob/main/comparison_filtering/comparison_count_mapq_0.png)             |      ![](https://github.com/TomasCumlin/scilife-project/blob/main/run_1_mapq_0/subst_count_mapq_0.png)             |


### Transition/Transversion Ratio 

| Data Batch        | Transition/Transversion Ratio |
|-------------------|-------------------------------|
| Untrimmed         | 0.7476962788920678            |
| Filtered_8        | 0.8352810260771367            |
| Filtered_5        | 0.942608295918704             |
| Tail_5            | 0.8572438307686426            |
| Tail_5_Filtered_8 | 0.952785433150744             |
| Tail_5_Filtered_5 | 1.0780414958156466            |
| Mapq_0| 0.7466079252225309            |

_Table x. The number of transition substitutions have been devided with the number of transversion substitutions for the different data batches._

### Variants Check - Expected Variants Detected in Data

| Data (batch)      | Variants Detected (%) | Variants Not Detected (%) |
|-------------------|-----------------------|---------------------------|
| Untrimmed         |                   100 |                         0 |
| Filtered_8        | 99.51                 |                     00.49 |
| Filtered_5        | 99.51                 |                     00.49 |
| Tail_5            | 100                   |                         0 |
| Tail_5_Filtered_8 | 99.51                 |                     00.49 |
| Tail_5_Filtered_5 | 99.51                 |                     00.49 |
| MapQ_0 | 100                 |                     0 |

_Table x. A summary of percentage of expected variants that were detected and not detected in the different data batches. In those batches were detected variants did not reach 100 percent, it was one variant at location 55242464 that had been filtered out._




### Top Substitutions 

**Untrimmed**

![](https://github.com/TomasCumlin/scilife-project/blob/main/run_1_untrimmed/top_subst_untrimmmed.png)

**Untrimmed, >=8 substs filtered**

![](https://github.com/TomasCumlin/scilife-project/blob/main/run_2_untrimmed_filter_8/top_subst_filtered_8.png)

**Untrimmed, >=5 substs filtered**

![](https://github.com/TomasCumlin/scilife-project/blob/main/run_2_untrimmed_filter_5/top_subst_filtered_5.png)

**Trimmed 5bp tail, >=8 substs filtered**

![](https://github.com/TomasCumlin/scilife-project/blob/main/run_2_tail_5_filter_8/top_subst_tail_5_filtered_8.png)

**Trimmed 5bp tail, >=5 substs filtered**

![](https://github.com/TomasCumlin/scilife-project/blob/main/run_2_tail_5_filter_5/top_subst_tail_5_filtered_5.png)

**Untrimmed, mapq=0 filtered**

![](https://github.com/TomasCumlin/scilife-project/blob/main/run_1_mapq_0/top_subst_mapq_0.png)


## Variants Abundance - Expected vs Observed 

|  Untrimmed| Untrimmed, >=8 substitutions filtered  |
|---|---|
| ![](https://github.com/TomasCumlin/scilife-project/blob/main/variants_frequencies_plots/vc_check_correlation_unfiltered_updated.png) | ![](https://github.com/TomasCumlin/scilife-project/blob/main/variants_frequencies_plots/vc_check_correlation_Filtered_8.png)  |

_Fig x. The regression between the expected frequency of certain variants and the observed variant frequencies in data where reads with 8 or more substitutions have been filtered out._

|  Untrimmed| Untrimmed, >=5 substitutions filtered  |
|---|---|
| ![](https://github.com/TomasCumlin/scilife-project/blob/main/variants_frequencies_plots/vc_check_correlation_unfiltered_updated.png) | ![](https://github.com/TomasCumlin/scilife-project/blob/main/variants_frequencies_plots/vc_check_correlation_Filtered_5.png) |

_Fig x. The regression between the expected frequency of certain variants and the observed variant frequencies in data where reads with 5 or more substitutions have been filtered out._

|  Untrimmed| Trimmed from tail, 5bp |
|---|---|
| ![](https://github.com/TomasCumlin/scilife-project/blob/main/variants_frequencies_plots/vc_check_correlation_unfiltered_updated.png) | ![](https://github.com/TomasCumlin/scilife-project/blob/main/variants_frequencies_plots/vc_check_correlation_taiL_5.png) |

_Fig x. The regression between the expected frequency of certain variants and the observed variant frequencies in data where reads are trimmed with 5 pb from the tail._

|  Untrimmed| Trimmed from tail, 5bp, >=8 substitutions filtered  |
|---|---|
| ![](https://github.com/TomasCumlin/scilife-project/blob/main/variants_frequencies_plots/vc_check_correlation_unfiltered_updated.png) | ![](https://github.com/TomasCumlin/scilife-project/blob/main/variants_frequencies_plots/vc_check_correlation_taiL_5_filtered_8.png)|

_Fig x. The regression between the expected frequency of certain variants and the observed variant frequencies in data where reads have been trimmed with 5 bp from the tail and reads with 8 or more substitutions have been filtered out._

|  Untrimmed| Trimmed from tail, 5bp, >=5 substitutions filtered  |
|---|---|
| ![](https://github.com/TomasCumlin/scilife-project/blob/main/variants_frequencies_plots/vc_check_correlation_unfiltered_updated.png) | ![](https://github.com/TomasCumlin/scilife-project/blob/main/variants_frequencies_plots/vc_check_correlation_taiL_5_filtered_5.png)|

_Fig x. The regression between the expected frequency of certain variants and the observed variant frequencies in data where reads have been trimmed with 5 bp from the tail and reads with 5 or more substitutions have been filtered out._
|  Untrimmed| Umtrimmed, Reads of mapq 0 filtered |
|---|---|
| ![](https://github.com/TomasCumlin/scilife-project/blob/main/variants_frequencies_plots/vc_check_correlation_unfiltered_updated.png) | ![](https://github.com/TomasCumlin/scilife-project/blob/main/variants_frequencies_plots/vc_check_correlation_mapq_0.png)|

_Fig x. The regression between the expected frequency of certain variants and the observed variant frequencies in data where reads have been trimmed with 5 bp from the tail and reads with 5 or more substitutions have been filtered out._


## Read Counts

| Data Batch        | # Reads in BAM-file | Absolute difference from untrimmed  |
|-------------------|---------------------|-------------------------------------|
| Untrimmed         |           115661286 |                                   0 |
| Filtered_8        |           113494515 |                             2166771 |
| Filtered_5        |           111344365 |                             4316921 |
| Tail_5            |           115201122 |                              460164 |
| Tail_5_Filtered_8 |           113292155 |                             2369131 |
| Tail_5_Filtered_5 |           111325543 |                             4335743 |
| MapQ_0 |           112745502 |                             2915784 |

_Table x. The number of reads abundant in the BAM-file of each data batch is presented in the second column. The third column displays how many reads differs in the BAM-files from the BAM-file of unfiltered and untrimmed data._

# Coverage, run 1

### Coverage of the untrimmed data

![](https://github.com/TomasCumlin/scilife-project/blob/main/coverage_data/coverage_Untrimmmed.png)
_Figure x. The coverage as counts for each position given in the BED-file. _


### Coverage Difference between untrimmed data and processed data. 

| Untrimmed_Filtered_8     | Untrimmed_Filteredout_8     |
|--------------------------|-----------------------------|
|          ![](https://github.com/TomasCumlin/scilife-project/blob/main/coverage_data/all_cov_dif_untrimmed_filtered_8.png)                |         ![](https://github.com/TomasCumlin/scilife-project/blob/main/coverage_data/all_cov_dif_untrimmed_filteredout_8.png)                    |
| **Untrimmed_Filtered_5** | **Untrimmed_Filteredout_5** |
|           ![](https://github.com/TomasCumlin/scilife-project/blob/main/coverage_data/all_cov_dif_untrimmed_filtered_5.png)               |                ![](https://github.com/TomasCumlin/scilife-project/blob/main/coverage_data/all_cov_dif_untrimmed_filteredout_5.png)             |
| **Tail_5_Filtered_8**    | **Tail_5_Filteredout_8**    |
|           ![](https://github.com/TomasCumlin/scilife-project/blob/main/coverage_data/all_cov_dif_tail_5_filtered_8.png)               |       ![](https://github.com/TomasCumlin/scilife-project/blob/main/coverage_data/all_cov_dif_tail_5_filteredout_8.png)                      |
| **Tail_5_Filtered_5**    | **Tail_5_Filteredout_5**    |
|             ![](https://github.com/TomasCumlin/scilife-project/blob/main/coverage_data/all_cov_dif_tail_5_filtered_5.png)             |          ![](https://github.com/TomasCumlin/scilife-project/blob/main/coverage_data/all_cov_dif_tail_5_filteredout_5.png)                   |



### Positions with highest coverage difference between untrimmed data and processed data. 

**Untrimmed_Filtered_8**

![](https://github.com/TomasCumlin/scilife-project/blob/main/coverage_data/highest_cov_diff_untrimmed_filtered_8.png)


**Untrimmed_Filtered_5**

![](https://github.com/TomasCumlin/scilife-project/blob/main/coverage_data/highest_cov_diff_untrimmed_filtered_5.png)


**Tail_5_Filtered_8**
![](https://github.com/TomasCumlin/scilife-project/blob/main/coverage_data/highest_cov_diff_tail_5_filtered_8.png)



**Tail_5_Filtered_5**
![](https://github.com/TomasCumlin/scilife-project/blob/main/coverage_data/highest_cov_diff_tail_5_filtered_5.png)


# Run 1, Mapq > 40 removed

### Substitutions counts and frequencies

| Untrimmed and Unfiltered | Reads with Mapq > 40 removied   |
|--------------------------|--------------------------|
| ![](https://github.com/TomasCumlin/scilife-project/blob/main/run_1_untrimmed/subst_count_untrimmed.png) |  ![](https://github.com/TomasCumlin/scilife-project/blob/main/run_1_untrimmed_mapq_40/subst_count_mapq_40.png)   |
| ![](https://github.com/TomasCumlin/scilife-project/blob/main/run_1/subst_freq.png) | ![](https://github.com/TomasCumlin/scilife-project/blob/main/run_1_untrimmed_mapq_40/subst_freq_mapq_40.png) |


### Removed data

![](https://github.com/TomasCumlin/scilife-project/blob/main/run_1_untrimmed_mapq_40/comparison_count_mapq_40.png)

### Top substitutions 

**Untrimmed and Unfiltered**

![](https://github.com/TomasCumlin/scilife-project/blob/main/run_1_untrimmed/top_subst_untrimmmed.png)

**Reads with Mapq > 40 removied **

![](https://github.com/TomasCumlin/scilife-project/blob/main/run_1_untrimmed_mapq_40/top_subst_mapq_40.png)


### Variant Calling check

| Untrimmed and Unfiltered | Reads with Mapq > 40 removied   |
|--------------------------|--------------------------|
| ![](https://github.com/TomasCumlin/scilife-project/blob/main/variants_frequencies_plots/vc_check_correlation_unfiltered_updated.png) |  ![](https://github.com/TomasCumlin/scilife-project/blob/main/run_1_untrimmed_mapq_40/vc_check_correlation_mapq_40.png)  |

_100% expected variants detected in filtered data. _


