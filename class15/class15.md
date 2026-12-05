# Class 15: Using AWS Instances
Josephine Alexandra (200322329)

- [1. Background](#1-background)
- [2. Software Update](#2-software-update)
- [3. Download Sequences](#3-download-sequences)
- [4. Inspect Sequences](#4-inspect-sequences)
- [5. Running Command Line BLAST](#5-running-command-line-blast)
- [6. Running More BLAST Jobs](#6-running-more-blast-jobs)
- [7. Producing a TSV Output](#7-producing-a-tsv-output)
- [8. Transfer Your Results Back to Your
  Computer](#8-transfer-your-results-back-to-your-computer)
- [9. Analyze Your Results in R](#9-analyze-your-results-in-r)

# 1. Background

# 2. Software Update

# 3. Download Sequences

# 4. Inspect Sequences

> **Q1.** What does the star character accomplish in gunzip \*.faa.gz
> command here?

> **Answer:** The star character matches any sequence of zero or more
> characters in a filename. In the command gunzip *.faa.gz, your
> command-line shell expands* .faa.gz into a list of all files in your
> current directory that end with .faa.gz before passing them to gunzip
> to be decompressed.

> **Q2.** How many sequences are in this mouse.1.protein.faa file? Hint:
> Try using grep to figure this out…

> To find out how many sequences are in mouse.1.protein.faa using grep,
> run the following command on AWS: grep -c “^\>” mouse.1.protein.faa.
> The ^ symbol anchors the search to the very beginning of a line,
> ensuring you only match lines that start with \> (and not any \>
> symbols that appear elsewhere in the text). -c tells grep to count the
> number of matching lines rather than printing them all out to your
> screen.

> **Answer:** There are 57,055 sequences.

> **Q3.** What happens if you run the above head command without the \>
> mm-first.fa part?

> **Answer:** If you run the above head command (head -11
> mouse.1.protein.faa \> mm-first.fa) without the \> mm-first.fa part,
> the first 11 lines of mouse.1.protein.faa would be printed directly to
> your terminal screen instead of being saved into a file.

> **Q4.** What happens if you were to use two ‘\>’ symbols (i.e. \>\>
> mm-first.fa)

> **Answer:** The \>\> operator would add the output to the end of
> mm-first.fa rather than overwriting it. If mm-first.fa already exists,
> you would end up with duplicate sequences added to the bottom of the
> file instead of a clean file with just those first lines.

# 5. Running Command Line BLAST

# 6. Running More BLAST Jobs

> **Q5.** How would you determine how many sequences are in the
> mm-second.fa file?

> **Answer:** To determine how many sequences are in the mm-second.fa
> file, use grep to count the number of FASTA header lines starting with
> \>: grep -c “^\>” mm-second.fa. ^\> matches only lines that begin with
> the \> character (each FASTA sequence header). -c returns the total
> count of those matching lines rather than printing the headers
> themselves.

# 7. Producing a TSV Output

# 8. Transfer Your Results Back to Your Computer

# 9. Analyze Your Results in R

> Read TSV results mm-second.x.zebrafish.tsv file into R.

``` r
res <- read.delim("mm-second.x.zebrafish.tsv", header=FALSE)

# Set the columns
colnames(res) <- c("qseqid", "sseqid", "pident", "length", "mismatch", "gapopen", "qstart", "qend", "sstart", "send", "evalue", "bitscore")
```

> **Q6.** From reading your results into R how many alignments did we
> generate statistics for in total?

``` r
# Check the total number of alignments (rows) for Q6
nrow(res)
```

    [1] 52447

> **Answer:** There are 52447 alignments.

> **Q7.** Using the ggplot2 package make a histogram of the bitscore
> values. What do you notice here? Recall that larger bitscores are
> better. What are the 6 number summary statistics of these bitscore
> values?

``` r
library(ggplot2)
ggplot(res, aes(x=bitscore)) + geom_histogram(bins=30)
```

![](class15_files/figure-commonmark/unnamed-chunk-3-1.png)

``` r
summary(res$bitscore)
```

       Min. 1st Qu.  Median    Mean 3rd Qu.    Max. 
       26.2   184.0   225.0   223.3   266.0   897.0 

> **Answer:** I notice that the distribution is heavily right-skewed
> (positively skewed). The majority of alignments have very low
> bitscores, representing weak or random background matches, while few
> alignments have high bitscores, representing strong matches. According
> to the 6-number summary, the minimum is 26.2, the 1st quartile is 184,
> the median is 225, the mean is 223.3, the 3rd quartile is 266, and the
> max is 897.

> **Q8.** From a new plot determine if there is a straightforward
> relationship between percent identity (pident) and bitscore (bitscore)
> for the alignments we generated (i.e. a plot of pident vs bitscore)?

``` r
ggplot(res, aes(x=pident, y=bitscore)) + geom_point(alpha=0.1)
```

![](class15_files/figure-commonmark/unnamed-chunk-4-1.png)

> **Answer:** There is no straightforward relationship between percent
> identity and bitscore. bitscore also depends on alignment length.

> **Q9.** Finally, generate the following plot with associated trend
> line?

``` r
ggplot(res, aes(x = pident * length, y = bitscore)) +
  geom_point(alpha = 0.1) +
  geom_smooth(method = "lm", color = "red") +
  xlab("Percent Identity * Alignment Length") +
  ylab("Bit Score")
```

    `geom_smooth()` using formula = 'y ~ x'

![](class15_files/figure-commonmark/unnamed-chunk-5-1.png)

> **Q10.** Can you generate a similar plot with -log(evalue) on the
> y-axis? Why do we typically work with -log values in this case? Note
> that an E-value of exactly 0 gives Inf here, so those points will be
> dropped from your plot.

``` r
ggplot(res, aes(x = pident * length, y = -log(evalue))) +
  geom_point(alpha = 0.1) +
  geom_smooth(method = "lm", color = "red") +
  xlab("Percent Identity * Alignment Length") +
  ylab("-log(E-value)")
```

    `geom_smooth()` using formula = 'y ~ x'

    Warning: Removed 284 rows containing non-finite outside the scale range
    (`stat_smooth()`).

![](class15_files/figure-commonmark/unnamed-chunk-6-1.png)

> **Answer:** We typically work with -log values in this case because
> E-values span orders of magnitude down to tiny numbers near zero,
> compressing most points onto the axis on a linear scale. Also, taking
> the negative log converts tiny probabilities into large positive
> values so higher values represent stronger matches, matching the
> direction of bitscore.
