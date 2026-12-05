# Class 07: Hands on with Principal Component Analysis (PCA)
Josephine Alexandra (200322329)

- [Overview](#overview)
- [1. PCA of UK food data](#1-pca-of-uk-food-data)
  - [Data Import](#data-import)
  - [Checking Your Data](#checking-your-data)
  - [Spotting Major Differences and
    Trends](#spotting-major-differences-and-trends)
  - [Pairs Plots and Heatmaps](#pairs-plots-and-heatmaps)
  - [PCA to the rescue](#pca-to-the-rescue)
  - [Digging Deeper (Variable
    Loadings)](#digging-deeper-variable-loadings)
- [2. PCA of RNA-seq data](#2-pca-of-rna-seq-data)
  - [Gene Loadings](#gene-loadings)

# Overview

> In this lab, we will perform a principal component analysis of several
> different data sets of increasing complexity and examine the results.

# 1. PCA of UK food data

## Data Import

> First, we will import our data by reading the provided UK_foods.csv
> input file

``` r
url <- "https://tinyurl.com/UK-foods"
x <- read.csv(url)
```

> **Q1.** How many rows and columns are in your new data frame named x?
> What R functions could you use to answer this question?

> **Answer:** There are 17 rows and 5 columns.

``` r
# The nrow() function returns the number of rows
nrow(x)
```

    [1] 17

``` r
# The ncol(x) function returns the number of columns
ncol(x)
```

    [1] 5

``` r
# The dim() function returns the number of rows AND columns
dim(x)
```

    [1] 17  5

## Checking Your Data

> Second, we will check our imported data

``` r
# The View() function displays all the data in a new tab in RStudio
# The head() function prints the first 6 rows of the dataset
# The tail() function prints the last 6 rows of the dataset
## Preview the first 6 rows
head(x)
```

                   X England Wales Scotland N.Ireland
    1         Cheese     105   103      103        66
    2  Carcass_meat      245   227      242       267
    3    Other_meat      685   803      750       586
    4           Fish     147   160      122        93
    5 Fats_and_oils      193   235      184       209
    6         Sugars     156   175      147       139

> Correct the row names so that we have 4 columns not 5

``` r
# The rownames() function sets row names for data frames
rownames(x) <- x[,1]
# A negative index removes elements
# Here, the -1 column index removes the first column
x <- x[,-1]
head(x)
```

                   England Wales Scotland N.Ireland
    Cheese             105   103      103        66
    Carcass_meat       245   227      242       267
    Other_meat         685   803      750       586
    Fish               147   160      122        93
    Fats_and_oils      193   235      184       209
    Sugars             156   175      147       139

> Check the dimensions again

``` r
dim(x)
```

    [1] 17  4

> Alternative approach to correcting row names

``` r
# Read the data file and set the row.names argument of read.csv
# to be the first column
# (i.e. use argument setting row.names=1)
x <- read.csv(url, row.names=1)
head(x)
```

                   England Wales Scotland N.Ireland
    Cheese             105   103      103        66
    Carcass_meat       245   227      242       267
    Other_meat         685   803      750       586
    Fish               147   160      122        93
    Fats_and_oils      193   235      184       209
    Sugars             156   175      147       139

> **Q2.** Which approach to solving the ‘row-names problem’ mentioned
> above do you prefer and why? Is one approach more robust than another
> under certain circumstances?

> **Answer:** I prefer the second approach because it is faster and more
> robust than the first approach. If you run the first code (x \<-
> x\[,-1\]) more than once, you lose the first column every time the
> code is executed.

## Spotting Major Differences and Trends

> Generate a bar plot using base R

``` r
barplot(as.matrix(x), beside=T, col=rainbow(nrow(x)))
```

![](class07_files/figure-commonmark/unnamed-chunk-7-1.png)

> **Q3.** Changing what optional argument in the above barplot()
> function results in the following plot?

> **Answer:** Changing the beside argument from true to false should
> stack the bars.

``` r
# The beside argument controls how multiple groups of data are displayed
# beside = TRUE creates a side-by-side (grouped) bar chart
# beside = FALSE creates a stacked bar chat
barplot(as.matrix(x), beside=F, col=rainbow(nrow(x)))
```

![](class07_files/figure-commonmark/unnamed-chunk-8-1.png)

> Tidying data

``` r
# Install the package tidyr
# install.packages("tidyr")
# Load the package tidyr
library(tidyr)

# Convert data to long format for ggplot with 'pivot_longer()'
x_long <- x |> tibble::rownames_to_column("Food") |> pivot_longer(cols = -Food, 
names_to = "Country", values_to = "Consumption")
dim(x_long)
```

    [1] 68  3

``` r
head(x_long)
```

    # A tibble: 6 × 3
      Food            Country   Consumption
      <chr>           <chr>           <int>
    1 "Cheese"        England           105
    2 "Cheese"        Wales             103
    3 "Cheese"        Scotland          103
    4 "Cheese"        N.Ireland          66
    5 "Carcass_meat " England           245
    6 "Carcass_meat " Wales             227

> Generate a grouped barplot using ggplot

``` r
library(ggplot2)
ggplot(x_long) + aes(x = Country, y = Consumption, fill = Food) + 
geom_col(position = "dodge") + theme_bw()
```

![](class07_files/figure-commonmark/unnamed-chunk-10-1.png)

> **Q4.** Changing what optional argument in the above ggplot() code
> results in a stacked barplot figure?

> **Answer:** Changing the position argument in the geom_col() function
> from dodge to stack stacks the bars.

``` r
# The position argument in the geom_col() function controls how
# multiple groups of data are displayed similar to the beside argument
# position = "dodge" creates a side-by-side (grouped) bar chart
# position = "stack" creates a stacked bar chat
ggplot(x_long) + aes(x = Country, y = Consumption, fill = Food) + 
geom_col(position = "stack") + theme_bw()
```

![](class07_files/figure-commonmark/unnamed-chunk-11-1.png)

## Pairs Plots and Heatmaps

> **Q5.** We can use the pairs() function to generate all pairwise plots
> for our countries. Can you make sense of the following code and
> resulting figure? What does it mean if a given point lies on the
> diagonal for a given plot?

> **Answer:** In the first row, England is the y axis for all plots.
> Wales is the x axis for the second plot, Scotland for the third, and
> N. Ireland for the fourth. If a given point lies on the diagonal, it
> means that equal amounts of food is being consumed by people from both
> countries.

``` r
pairs(x, col=rainbow(nrow(x)), pch=16)
```

![](class07_files/figure-commonmark/unnamed-chunk-12-1.png)

> Generate a heatmap

``` r
# install.packages("pheatmap")
library(pheatmap)
pheatmap(as.matrix(x))
```

![](class07_files/figure-commonmark/unnamed-chunk-13-1.png)

> **Q6.** Based on the pairs and heatmap figures, which countries
> cluster together and what does this suggest about their food
> consumption patterns? Can you easily tell what the main differences
> between N. Ireland and the other countries of the UK in terms of this
> dataset?

> **Answer:** England and Wales cluster closest together. This suggests
> that food consumption patterns in England, Wales, and Scotland are
> relatively similar to one another, with England and Wales having the
> most nearly identical dietary profile. It is difficult to tell
> specific differences between N. Ireland and the other countries
> because of the similar hues.

## PCA to the rescue

``` r
# The prcomp() function performs Principal Component Analysis (PCA) on a given
# data matrix
# The t() function transposes a matrix or data frame (flipping its rows and
# columns)
pca <- prcomp(t(x))
summary(pca)
```

    Importance of components:
                                PC1      PC2      PC3       PC4
    Standard deviation     324.1502 212.7478 73.87622 2.921e-14
    Proportion of Variance   0.6744   0.2905  0.03503 0.000e+00
    Cumulative Proportion    0.6744   0.9650  1.00000 1.000e+00

> **Q7.** Complete the code below to generate a plot of PC1 vs PC2. The
> second line adds text labels over the data points.

``` r
# Create a data frame for plotting
df <- as.data.frame(pca$x)
df$Country <- rownames(df)

# Plot PC1 vs PC2 with ggplot
ggplot(pca$x) + aes(x=PC1, y=PC2, label=rownames(pca$x)) + geom_point(size=3) + 
geom_text(vjust=-0.5) + xlim(-270,500) + xlab("PC1") + 
ylab("PC2") + theme_bw()
```

![](class07_files/figure-commonmark/unnamed-chunk-15-1.png)

> **Q8.** Customize your plot so that the colors of the country names
> match the colors in our UK and Ireland map and table at start of this
> document.

``` r
# Create a vector that assigns colors to the countries in order (England, 
# Wales, Scotland, N. Ireland)
country_cols <- c("orange","red","blue","darkgreen")
# Plot PC1 vs PC2 with ggplot using color
# The color argument in the geom_text() function sets the text color
ggplot(pca$x) + aes(x=PC1, y=PC2, label=rownames(pca$x)) + geom_point(size=3) + 
geom_text(vjust=-0.5, col=country_cols) + xlim(-270,500) + xlab("PC1") + ylab("PC2") + theme_bw()
```

![](class07_files/figure-commonmark/unnamed-chunk-16-1.png)

> Calculate how much variation in the original data each PC accounts for

``` r
# pca$sdev returns the standard deviations of the principal components
# extracted during a PCA
# square pca$sdev to get the actual variance
v <- round(pca$sdev^2/sum(pca$sdev^2)*100)
v
```

    [1] 67 29  4  0

``` r
## or the second row here...
z <- summary(pca)
z$importance
```

                                 PC1       PC2      PC3          PC4
    Standard deviation     324.15019 212.74780 73.87622 2.921348e-14
    Proportion of Variance   0.67444   0.29052  0.03503 0.000000e+00
    Cumulative Proportion    0.67444   0.96497  1.00000 1.000000e+00

> This information can be summarized in a plot of the variances
> (eigenvalues) with respect to the principal component number
> (eigenvector number), which is given below

``` r
# Create scree plot with ggplot
variance_df <- data.frame(PC=factor(paste0("PC", 1:length(v)), 
levels=paste0("PC", 1:length(v))), Variance=v)

ggplot(variance_df) + aes(x=PC, y=Variance) + geom_col(fill="steelblue") + 
xlab("Principal Component") + ylab("Percent Variation") + theme_bw() + 
theme(axis.text.x=element_text(angle=0))
```

![](class07_files/figure-commonmark/unnamed-chunk-19-1.png)

## Digging Deeper (Variable Loadings)

> We can also consider the influence of each of the original variables
> upon the principal components (typically known as loading scores).

``` r
## Lets focus on PC1 as it accounts for > 90% of variance
ggplot(pca$rotation) + aes(x=PC1, y=reorder(rownames(pca$rotation), PC1)) + 
geom_col(fill="steelblue") + xlab("PC1 Loading Score") + ylab("") + 
theme_bw() + theme(axis.text.y=element_text(size=9))
```

![](class07_files/figure-commonmark/unnamed-chunk-20-1.png)

> **Q9.** Generate a similar ‘loadings plot’ for PC2. What two food
> groups feature prominently and what does PC2 mainly tell us about?

> **Answer:** Fresh potatoes and soft drinks are the prominent food
> groups. PC2 separates countries based on their consumption of fresh
> potatoes vs soft drinks (driven largely by Scotland at the positive
> end of PC2 and Wales at the negative end of PC2)

``` r
# Change the x-axis mapping from PC1 to PC2 so that the bar lengths represent 
# the loading scores for Principal Component 2
# Change the reordering variable inside the reorder() function from PC2 to PC2 
# so that the foods are sorted sequentially along the vertical axis 
# based on their PC2 values rather than PC1
# Changed the x-axis label from "PC1 Loading Score" to "PC2 Loading Score" to 
# accurately reflect the data being plotted
ggplot(pca$rotation) + aes(x=PC2, y=reorder(rownames(pca$rotation), PC2)) + 
geom_col(fill="steelblue") + xlab("PC2 Loading Score") + ylab("") + 
theme_bw() + theme(axis.text.y=element_text(size=9))
```

![](class07_files/figure-commonmark/unnamed-chunk-21-1.png)

# 2. PCA of RNA-seq data

> First, we will import our data by reading the provided expression.csv
> input file

``` r
url2 <- "https://tinyurl.com/expression-CSV"
rna.data <- read.csv(url2, row.names=1)
head(rna.data)
```

           wt1 wt2  wt3  wt4 wt5 ko1 ko2 ko3 ko4 ko5
    gene1  439 458  408  429 420  90  88  86  90  93
    gene2  219 200  204  210 187 427 423 434 433 426
    gene3 1006 989 1030 1017 973 252 237 238 226 210
    gene4  783 792  829  856 760 849 856 835 885 894
    gene5  181 249  204  244 225 277 305 272 270 279
    gene6  460 502  491  491 493 612 594 577 618 638

> **Q10.** How many genes and samples are in this data set? How many PCs
> do you think it will take to have a useful overview of this data set
> (see below).

> **Answer:** There are 100 genes and 11 samples. 2 PCAs are sufficient.
> In binary group setups, PC1 almost always captures the majority of
> variation, while PC2 captures any remaining secondary variation.

``` r
# Genes are rows and samples are columns
# Use the dim() function to find the number of the rows AND columns
dim(rna.data)
```

    [1] 100  10

> Generating barplots etc. to make sense of this data is really not an
> exciting or worthwhile option to consider. So lets do PCA and plot the
> results:

``` r
## Again we have to take the transpose of our data
pca <- prcomp(t(rna.data), scale=TRUE)

# Create data frame for plotting
df <- as.data.frame(pca$x)
df$Sample <- rownames(df)

## Plot with ggplot
ggplot(df) + aes(x=PC1, y=PC2, label=Sample) + geom_point(size=3) + 
geom_text(vjust=-0.5, size=3) + xlab("PC1") + ylab("PC2") + theme_bw()
```

![](class07_files/figure-commonmark/unnamed-chunk-24-1.png)

> Examine a summary of how much variation in the original data each PC
> accounts for

``` r
summary(pca)
```

    Importance of components:
                              PC1    PC2     PC3     PC4     PC5     PC6     PC7
    Standard deviation     9.6237 1.5198 1.05787 1.05203 0.88062 0.82545 0.80111
    Proportion of Variance 0.9262 0.0231 0.01119 0.01107 0.00775 0.00681 0.00642
    Cumulative Proportion  0.9262 0.9493 0.96045 0.97152 0.97928 0.98609 0.99251
                               PC8     PC9    PC10
    Standard deviation     0.62065 0.60342 3.3e-15
    Proportion of Variance 0.00385 0.00364 0.0e+00
    Cumulative Proportion  0.99636 1.00000 1.0e+00

> A quick scree plot summary of this Proportion of Variance for each PC
> can be obtained using ggplot:

``` r
# Calculate variance explained
pca.var <- pca$sdev^2
pca.var.per <- round(pca.var/sum(pca.var)*100,1)

# Create scree plot data
scree_df <- data.frame(PC=factor(paste0("PC", 1:10), levels=paste0("PC",1:10)), 
Variance=pca.var[1:10])

ggplot(scree_df) + aes(x=PC, y=Variance) + geom_col(fill="steelblue") + 
ggtitle("Quick scree plot") + xlab("Principal Component") + ylab("Variance") + theme_bw()
```

![](class07_files/figure-commonmark/unnamed-chunk-26-1.png)

> Let’s make another version showing percent variation:

``` r
## Percent variance is often more informative to look at
pca.var.per
```

     [1] 92.6  2.3  1.1  1.1  0.8  0.7  0.6  0.4  0.4  0.0

``` r
# Create percent variance scree plot
scree_pct_df <- data.frame(PC=factor(paste0("PC", 1:10), 
levels=paste0("PC", 1:10)), PercentVariation=pca.var.per[1:10])

ggplot(scree_pct_df) + aes(x=PC, y=PercentVariation) + 
geom_col(fill="steelblue") + ggtitle("Scree Plot") + 
xlab("Principal Component") + ylab("Percent Variation") + theme_bw()
```

![](class07_files/figure-commonmark/unnamed-chunk-28-1.png)

> Now lets make our own main PCA plot a bit more attractive and useful…

``` r
## A vector of colors for wt and ko samples
colvec <- colnames(rna.data)
colvec[grep("wt", colvec)] <- "red"
colvec[grep("ko", colvec)] <- "blue"

# Add condition to data frame
df$condition <- substr(df$Sample, 1,2)
df$color <- colvec

ggplot(df) + aes(x=PC1, y=PC2, color=color, label=Sample) + 
geom_point(size=3) + geom_text(vjust=-0.5, hjust=0.5, show.legend = FALSE) + 
scale_color_identity() + xlab(paste0("PC1 (", pca.var.per[1], "%)")) + 
ylab(paste0("PC2 (", pca.var.per[2], "%)")) + theme_bw()
```

![](class07_files/figure-commonmark/unnamed-chunk-29-1.png)

## Gene Loadings

> Let’s find the top 10 measurements (genes) that contribute most to pc1
> in either direction (+ or -).

``` r
loading_scores <- pca$rotation[,1]

## Find the top 10 measurements (genes) that contribute most to PC1 in
# either direction (+ or -)
gene_scores <- abs(loading_scores)
gene_score_ranked <- sort(gene_scores, decreasing=TRUE)

## Show the names of the top 10 genes
top_10_genes <- names(gene_score_ranked[1:10])
top_10_genes
```

     [1] "gene100" "gene66"  "gene45"  "gene68"  "gene98"  "gene60"  "gene21" 
     [8] "gene56"  "gene10"  "gene90" 
