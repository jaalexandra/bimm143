# Class 05: Data Visualization with GGPLOT
Josephine Alexandra (200322329)

- [Install the package ggplot2](#install-the-package-ggplot2)
- [Load the package ggplot2](#load-the-package-ggplot2)
- [Specify the dataset](#specify-the-dataset)
- [Specify aesthetics](#specify-aesthetics)
- [Specify a geom layer](#specify-a-geom-layer)
- [Add a trend line](#add-a-trend-line)
- [Add labels and theme](#add-labels-and-theme)
- [Read in our drug expression data](#read-in-our-drug-expression-data)
- [Use the nrow() function to find how many genes are in this
  dataset](#use-the-nrow-function-to-find-how-many-genes-are-in-this-dataset)
- [Use the colnames() function and the n(col) function to find out what
  the column names are and how many columns there
  are](#use-the-colnames-function-and-the-ncol-function-to-find-out-what-the-column-names-are-and-how-many-columns-there-are)
- [Use the table() function on the state column to find out how many
  ‘up’ regulated genes there
  are](#use-the-table-function-on-the-state-column-to-find-out-how-many-up-regulated-genes-there-are)
- [What fraction of total genes is
  up-regulated?](#what-fraction-of-total-genes-is-up-regulated)
- [Plot the dataset](#plot-the-dataset)
- [Add color](#add-color)
- [Add labels](#add-labels)

# Install the package ggplot2

``` r
# install.packages("ggplot2")
```

# Load the package ggplot2

``` r
library(ggplot2)
```

# Specify the dataset

``` r
ggplot(cars)
```

![](class05_files/figure-commonmark/unnamed-chunk-3-1.png)

# Specify aesthetics

``` r
ggplot(cars) + aes(x=speed, y=dist)
```

![](class05_files/figure-commonmark/unnamed-chunk-4-1.png)

# Specify a geom layer

``` r
ggplot(cars) + aes(x=speed, y=dist) + geom_point()
```

![](class05_files/figure-commonmark/unnamed-chunk-5-1.png)

# Add a trend line

``` r
ggplot(cars) + aes(x=speed, y=dist) + geom_point() + geom_smooth()
```

    `geom_smooth()` using method = 'loess' and formula = 'y ~ x'

![](class05_files/figure-commonmark/unnamed-chunk-6-1.png)

``` r
ggplot(cars) + aes(x=speed, y=dist) + geom_point() + geom_smooth(method="lm")
```

    `geom_smooth()` using formula = 'y ~ x'

![](class05_files/figure-commonmark/unnamed-chunk-7-1.png)

# Add labels and theme

``` r
ggplot(cars) + aes(x=speed, y=dist) + 
  geom_point() + 
  labs(title="Speed and Stopping Distance of Cars", 
       x="Speed (MPH)", 
       y="Stopping Distance (ft)") + 
  geom_smooth(method="lm", se=FALSE) + theme_bw()
```

    `geom_smooth()` using formula = 'y ~ x'

![](class05_files/figure-commonmark/unnamed-chunk-8-1.png)

# Read in our drug expression data

``` r
url <- "https://bioboot.github.io/bimm143_S20/class-material/up_down_expression.txt"
genes <- read.delim(url)
head(genes)
```

            Gene Condition1 Condition2      State
    1      A4GNT -3.6808610 -3.4401355 unchanging
    2       AAAS  4.5479580  4.3864126 unchanging
    3      AASDH  3.7190695  3.4787276 unchanging
    4       AATF  5.0784720  5.0151916 unchanging
    5       AATK  0.4711421  0.5598642 unchanging
    6 AB015752.4 -3.6808610 -3.5921390 unchanging

# Use the nrow() function to find how many genes are in this dataset

``` r
nrow(genes)
```

    [1] 5196

# Use the colnames() function and the n(col) function to find out what the column names are and how many columns there are

``` r
colnames(genes)
```

    [1] "Gene"       "Condition1" "Condition2" "State"     

``` r
ncol(genes)
```

    [1] 4

# Use the table() function on the state column to find out how many ‘up’ regulated genes there are

``` r
table(genes$State)
```

          down unchanging         up 
            72       4997        127 

# What fraction of total genes is up-regulated?

``` r
round(table(genes$State)/nrow(genes)*100, 2)
```

          down unchanging         up 
          1.39      96.17       2.44 

# Plot the dataset

``` r
ggplot(genes) + aes(x=Condition1, y=Condition2) + geom_point()
```

![](class05_files/figure-commonmark/unnamed-chunk-14-1.png)

# Add color

``` r
p <- ggplot(genes) + aes(x=Condition1, y=Condition2, col=State) + geom_point()
p
```

![](class05_files/figure-commonmark/unnamed-chunk-15-1.png)

``` r
p + scale_colour_manual(values=c("blue", "gray", "red"))
```

![](class05_files/figure-commonmark/unnamed-chunk-16-1.png)

# Add labels

``` r
p + scale_colour_manual(values=c("blue", "gray", "red")) +
  labs(title="Gene Expression Changes Upon Drug Treatment",
       x="Control(no drug)", y="Drug Treatment")
```

![](class05_files/figure-commonmark/unnamed-chunk-17-1.png)
