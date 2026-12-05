# Class 17: Genome Informatics
Josephine Alexandra (200322329)

> **Q13.** Read this file into R and determine the sample size for each
> genotype and their corresponding median expression levels for each of
> these genotypes.

``` r
# Read the data file into R
expr <- read.table("rs8067378_ENSG00000172057.6.txt")
```

``` r
# Check the first few rows to verify column names (sample, geno, exp)
head(expr)
```

       sample geno      exp
    1 HG00367  A/G 28.96038
    2 NA20768  A/G 20.24449
    3 HG00361  A/A 31.32628
    4 HG00135  A/A 34.11169
    5 NA18870  G/G 18.25141
    6 NA11993  A/A 32.89721

``` r
# Determine the sample size for each genotype
table(expr$geno)
```

    A/A A/G G/G 
    108 233 121 

``` r
# Calculate the median expression level for each genotype
tapply(expr$exp, expr$geno, median)
```

         A/A      A/G      G/G 
    31.24847 25.06486 20.07363 

``` r
# Alternative method using boxplot
# Save the output of the boxplot() function to an R object and examine this object
median <- boxplot(exp ~ geno, expr)
```

![](class17_files/figure-commonmark/unnamed-chunk-5-1.png)

``` r
print(median)
```

    $stats
             [,1]     [,2]     [,3]
    [1,] 15.42908  7.07505  6.67482
    [2,] 26.95022 20.62572 16.90256
    [3,] 31.24847 25.06486 20.07363
    [4,] 35.95503 30.55183 24.45672
    [5,] 49.39612 42.75662 33.95602

    $n
    [1] 108 233 121

    $conf
             [,1]     [,2]     [,3]
    [1,] 29.87942 24.03742 18.98858
    [2,] 32.61753 26.09230 21.15868

    $out
    [1] 51.51787 50.16704 51.30170 11.39643 48.03410

    $group
    [1] 1 1 1 1 2

    $names
    [1] "A/A" "A/G" "G/G"

``` r
print(paste(median$names, median$stats[3,]))
```

    [1] "A/A 31.248475" "A/G 25.06486"  "G/G 20.07363" 

> **Answer:** The sample size and median expression level for the A/A
> genotype is 108 and 31.24847, respectively. The sample size and median
> expression level for the A/G genotype is 233 and 25.06486,
> respectively. The sample size and median expression level for the G/G
> genotype is 121 and 20.07363, respectively.

> **Q14.** Generate a boxplot with a box per genotype, what could you
> infer from the relative expression value between A/A and G/G displayed
> in this plot? Does the SNP effect the expression of ORMDL3?

``` r
library(ggplot2)

ggplot(expr, aes(x=geno, y=exp, fill=geno)) + 
  geom_boxplot(notch=TRUE, outlier.shape=NA) + 
  geom_jitter(width=0.2, alpha=0.4) + 
  labs(x="Genotype", y="Expression") + 
  theme_bw() + 
  theme(legend.position="none")
```

![](class17_files/figure-commonmark/unnamed-chunk-8-1.png)

> **Answer:** It can be inferred that individuals with the A/A genotype
> have significantly higher relative expression of ORMDL3 (median
> ~31.25) compared to individuals with the G/G genotype (median ~20.07),
> while heterozygous A/G individuals show an intermediate expression
> level (median ~25.06). The SNP does affect the expression of ORMDL3.
> Having the A allele is associated with an increase in ORMDL3 gene
> expression, while having the G allele is associated with a reduction
> in ORMDL3 gene expression.
