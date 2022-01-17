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

___    
