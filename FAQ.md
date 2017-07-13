# FAQ
### What files are output from ichorCNA?
- `<sampleID>.seg`
    - Segments called by the Viterbi algorithm.  Format is compatible with IGV.
- `<sampleID>.seg.txt`
    - Same as `<sampleID>.seg` but also includes subclonal status of segments (0=clonal, 1=subclonal).  Format not compatible with IGV.
- `<sampleID>.cna.seg`
    - Estimated copy number, log ratio, and subclone status for each data point.
- `<sampleID>.params.txt`
    - Final converged parameters for optimal solution.  Also contains table of converged parameters for all solutions.
- `<sampleID>.correctedDepth.txt`
    - Log2 ratio of each data point after correction for GC and mappability biases.
- `<sampleID>.RData`
    - Saved R image after HMM has finished.
- `<sampleID>/`
    - Directory of plots
- `<sampleID>/<sampleID>_CNA_chr#.pdf`
    - Copy number plot for each individual chromosome.
- `<sampleID>/<sampleID>_bias.pdf`
    - Plots illustrating data before/after GC and mappability bias correction.
- `<sampleID>/<sampleID>_correct.pdf`
    - Genome wide plot of data before/after GC and mappability bias correction.
- `<sampleID>/<sampleID>_genomeWide_n##-p#.pdf`
    - Genome wide plot of data annotated for estimated copy number, tumor fraction, and ploidy for solution initialized with n and p.
- `<sampleID>/<sampleID>_genomeWide.pdf`
    - Genome wide plot of data annotated for estimated copy number, tumor fraction, and ploidy for solution chosen as optimal.
- `<sampleID>/<sampleID>_tpdf.pdf`
    - Plot of students-t distributions for each copy number state with parameters optimized.

### How do I know if my results are valid?
We recommend looking at the **GC-Map correction MAD** value, found in the `<sampleID>.params.txt` file, to assess if your results are valid.  A value greater than 0.3 usually indicates that the data is very noisy.  ichorCNA corrects for GC and mappability biases in the data but a high MAD score may indicate another source of noise that's not being corrected for.  To restrict your results to only “high quality” data we suggest only using samples with a **GC-Map correction MAD** less than 0.15 and also ensuring the mean coverage is at least 0.1x (not calculated by ichorCNA).

### Can/Should I perform exome sequencing on my sample?
For exome sequencing we recommend using a **Tumor Fraction** (params file) cutoff of greater than 0.1 without manual review.  It may also be possible to do exome sequencing for samples with an estimated **Tumor Fraction** between 0.05 and 0.1 but we recommend reviewing the genome wide plots for these cases and confirming that the correct solution was picked.  The model tends to err on the side of underestimating tumor fraction so it's possible that some of these cases can be rescued.
