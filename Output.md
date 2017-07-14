## Files output by ichorCNA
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

## Important Parameter Definitions
**Tumor Fraction**  
- fraction of DNA that is estimated to be tumor derived.  Equivalent to purity.  

**Ploidy**  
- average number of copies of the genome.  

**Subclone Fraction**  
- fraction of tumor derived DNA that is subclonal

**Fraction Genome Subclonal**  
- fraction of all bins that are subclonal

**Fraction CNA Subclonal**  
- fraction of copy number altered bins that are subclonal  

**GC-Map correction MAD**  
- median absolute deviation of data after GC and mappability correction.  Measure of the noise in the data.  

**n_est**  
- fraction of DNA that is estimated to be normal derived.  Equivalent to 1 - purity

**phi_est**  
- estimate of the average number of copies of the genome.

## Interpreting genome wide plots
Genome wide plots represent the log2 ratio copy number for each bin in the genome.  These data points have already been corrected for GC and mappability bias as well as with a panel of normals or matched normal sample if used.  The color of each data point corresponds to the estimated integer copy number.  The color mapping is:

- 1 copy = dark green
- 2 copies = blue
- 3 copies = brown
- 4+ copies = red  

The estimated segments are also plotted as horizontal lines.  A light green segment means that segment was predicted to be subclonal.  The estimated tumor fraction and ploidy is printed at the top of the plot as well.  To get more details for a particular segment, look in the `<sampleID>.seg` or `<sampleID>.seg.txt` file.  For specific values for each data point, look in the `<sampleID>.cna.seg` file.
