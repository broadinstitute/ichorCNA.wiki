There are 2 main steps in the analysis workflow:
1. Generating read count coverage information using `readCounter` from the HMMcopy suite.
2. Copy number analysis and prediction of tumor fraction using ichorCNA R package.  

The analysis workflow has also been written into a [Snakemake Workflow](https://github.com/broadinstitute/ichorCNA/wiki/SnakeMake-pipeline-for-ichorCNA)

## Generate Read Count File
To create a WIG file from a ULP-WGS BAM, use HMMcopy's `readCounter`.  This example would create a WIG file with 1Mb bins across all chromosomes and only include reads with a mapping quality greater than 20.  

**Note:** The BAM file must be indexed! The index file must end with `.bam.bai` and be located in the same directory. 

    /path/to/HMMcopy/bin/readCounter --window 1000000 --quality 20 \
    --chromosome "1,2,3,4,5,6,7,8,9,10,11,12,13,14,15,16,17,18,19,20,21,22,X,Y" \
    /path/to/my.bam > /path/to/my.wig

## Run ichorCNA
The easiest way to manually run ichorCNA is to use `runIchorCNA.R` provided in the `ichorCNA/scripts/` directory. 
Here is an example of how to launch the R script from the command line:

    Rscript /path/to/ichorCNA/scripts/runIchorCNA.R --id tumor_sample \
      --WIG /path/to/tumor.wig --ploidy "c(2,3)" --normal "c(0.5,0.6,0.7,0.8,0.9)" --maxCN 5 \
      --normalPanel /path/to/ichorCNA/inst/extdata/HD_ULP_PoN_1Mb_median_normAutosome_mapScoreFiltered_median.rds \
      --includeHOMD False --chrs "c(1:22, \"X\")" --chrTrain "c(1:22)" \
      --estimateNormal True --estimatePloidy True --estimateScPrevalence True \
      --scStates "c(1,3)" --txnE 0.9999 --txnStrength 10000 --outDir ./

<a name="tuning-parameters"></a>
## Tuning ichorCNA Parameters ## 
