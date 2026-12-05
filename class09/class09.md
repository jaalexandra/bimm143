# Class 09: Candy Mini-Project
Josephine Alexandra (200322329)

- [1 Background](#1-background)
- [2 Importing candy data](#2-importing-candy-data)
  - [2.1 What Is in the Dataset?](#21-what-is-in-the-dataset)
  - [2.2 What Is Your Favorite Candy?](#22-what-is-your-favorite-candy)
- [The skimr::skim() function](#the-skimrskim-function)
- [3 Exploratory Analysis](#3-exploratory-analysis)
- [4 Overall Candy Rankings](#4-overall-candy-rankings)
  - [4.0.1 Time to Add Some Useful
    Color](#401-time-to-add-some-useful-color)
- [5 Taking a Look at Pricepercent](#5-taking-a-look-at-pricepercent)
- [6 Exploring the Correlation
  Structure](#6-exploring-the-correlation-structure)
- [7 Principal Component Analysis](#7-principal-component-analysis)
- [8 Summary](#8-summary)

# 1 Background

> In this mini-project, you will explore FiveThirtyEight’s Halloween
> Candy dataset. FiveThirtyEight, sometimes rendered as just 538, is an
> American website that focuses mostly on opinion poll analysis,
> politics, economics, and sports blogging. They recently ran a rather
> large poll to determine which candy their readers like best.

# 2 Importing candy data

``` r
candy_file <- "candy-data.csv"

candy = read.csv(candy_file, row.names=1)
head(candy)
```

                 chocolate fruity caramel peanutyalmondy nougat crispedricewafer
    100 Grand            1      0       1              0      0                1
    3 Musketeers         1      0       0              0      1                0
    One dime             0      0       0              0      0                0
    One quarter          0      0       0              0      0                0
    Air Heads            0      1       0              0      0                0
    Almond Joy           1      0       0              1      0                0
                 hard bar pluribus sugarpercent pricepercent winpercent
    100 Grand       0   1        0        0.732        0.860   66.97173
    3 Musketeers    0   1        0        0.604        0.511   67.60294
    One dime        0   0        0        0.011        0.116   32.26109
    One quarter     0   0        0        0.011        0.511   46.11650
    Air Heads       0   0        0        0.906        0.511   52.34146
    Almond Joy      0   1        0        0.465        0.767   50.34755

## 2.1 What Is in the Dataset?

> **Q1.** How many different candy types are in this dataset?

``` r
# The nrow() function returns the number of rows in a data frame
nrow(candy)
```

    [1] 85

> **Answer:** There are 85 different candy types.

> **Q2.** How many fruit candy types are in this dataset?

``` r
# The sum() function returns the sum of all the values present in its arguments
# The $ operator extracts a column from a data frame
sum(candy$fruity)
```

    [1] 38

> **Answer:** There are 38 fruit candy types.

## 2.2 What Is Your Favorite Candy?

> We can find the winpercent value for Twix by using its name to access
> the corresponding row of the dataset.

``` r
candy["Twix",]$winpercent
```

    [1] 81.64291

> An alternate way to do this is with the help of the dplyr package that
> we have seen previously.

``` r
library(dplyr)
```

    Attaching package: 'dplyr'

    The following objects are masked from 'package:stats':

        filter, lag

    The following objects are masked from 'package:base':

        intersect, setdiff, setequal, union

``` r
candy |> 
  filter(row.names(candy)=="Twix") |> 
  select(winpercent)
```

         winpercent
    Twix   81.64291

> **Q3.** What is your favorite candy(other than Twix) in the dataset
> and what is it’s winpercent value?

``` r
candy["Snickers",]$winpercent
```

    [1] 76.67378

> **Answer:** My favorite candy is Snickers, which has a winpercent
> value of 76.67378.

> **Q4.** What is the winpercent value for “Kit Kat”?

``` r
candy["Kit Kat",]$winpercent
```

    [1] 76.7686

> **Answer:** The winpercent value for Kit Kat is 76.7686.

> **Q5.** What is the winpercent value for “Tootsie Roll Snack Bars”?

``` r
candy["Tootsie Roll Snack Bars",]$winpercent
```

    [1] 49.6535

> **Answer:** The winpercent value for Tootsie Roll Snack Bars is
> 49.6535.

# The skimr::skim() function

``` r
#install.packages("skimr")
library("skimr")
skim(candy)
```

|                                                  |       |
|:-------------------------------------------------|:------|
| Name                                             | candy |
| Number of rows                                   | 85    |
| Number of columns                                | 12    |
| \_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_   |       |
| Column type frequency:                           |       |
| numeric                                          | 12    |
| \_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_ |       |
| Group variables                                  | None  |

Data summary

**Variable type: numeric**

| skim_variable | n_missing | complete_rate | mean | sd | p0 | p25 | p50 | p75 | p100 | hist |
|:---|---:|---:|---:|---:|---:|---:|---:|---:|---:|:---|
| chocolate | 0 | 1 | 0.44 | 0.50 | 0.00 | 0.00 | 0.00 | 1.00 | 1.00 | ▇▁▁▁▆ |
| fruity | 0 | 1 | 0.45 | 0.50 | 0.00 | 0.00 | 0.00 | 1.00 | 1.00 | ▇▁▁▁▆ |
| caramel | 0 | 1 | 0.16 | 0.37 | 0.00 | 0.00 | 0.00 | 0.00 | 1.00 | ▇▁▁▁▂ |
| peanutyalmondy | 0 | 1 | 0.16 | 0.37 | 0.00 | 0.00 | 0.00 | 0.00 | 1.00 | ▇▁▁▁▂ |
| nougat | 0 | 1 | 0.08 | 0.28 | 0.00 | 0.00 | 0.00 | 0.00 | 1.00 | ▇▁▁▁▁ |
| crispedricewafer | 0 | 1 | 0.08 | 0.28 | 0.00 | 0.00 | 0.00 | 0.00 | 1.00 | ▇▁▁▁▁ |
| hard | 0 | 1 | 0.18 | 0.38 | 0.00 | 0.00 | 0.00 | 0.00 | 1.00 | ▇▁▁▁▂ |
| bar | 0 | 1 | 0.25 | 0.43 | 0.00 | 0.00 | 0.00 | 0.00 | 1.00 | ▇▁▁▁▂ |
| pluribus | 0 | 1 | 0.52 | 0.50 | 0.00 | 0.00 | 1.00 | 1.00 | 1.00 | ▇▁▁▁▇ |
| sugarpercent | 0 | 1 | 0.48 | 0.28 | 0.01 | 0.22 | 0.47 | 0.73 | 0.99 | ▇▇▇▇▆ |
| pricepercent | 0 | 1 | 0.47 | 0.29 | 0.01 | 0.26 | 0.47 | 0.65 | 0.98 | ▇▇▇▇▆ |
| winpercent | 0 | 1 | 50.32 | 14.71 | 22.45 | 39.14 | 47.83 | 59.86 | 84.18 | ▃▇▆▅▂ |

> **Q6.** Is there any variable/column that looks to be on a different
> scale to the majority of the other columns in the dataset?

> **Answer:** Yes, winpercent is on a significantly different scale.
> Most columns (like chocolate, fruity, sugarpercent, pricepercent) have
> a zero to one scale. However, winpercent ranges between 22.45 to
> 84.18, which suggests that it is expressed as a percentage scale from
> 0 to 100.

> **Q7.** What do you think a zero and one represent for the
> candy\$chocolate column?

> **Answer:** A zero represents that the candy does not contain
> chocolate, while a one represents that the candy does contain
> chocolate.

# 3 Exploratory Analysis

> **Q8.** Plot a histogram of winpercent values using both base R and
> ggplot2.

``` r
hist(candy$winpercent)
```

![](class09_files/figure-commonmark/unnamed-chunk-10-1.png)

``` r
library(ggplot2)

ggplot(candy, aes(winpercent)) + 
  geom_histogram(binwidth=5, fill="blue", color="black", alpha=0.7) + 
  labs(title="Histogram of winpercent", x="winpercent", y="Frequency")
```

![](class09_files/figure-commonmark/unnamed-chunk-11-1.png)

> **Q9.** Is the distribution of winpercent values symmetrical?

> **Answer:** No, the distribution of winpercent values is not
> symmetrical.

> **Q10.** Is the center of the distribution above or below 50%?

> **Answer:** The distribution is slightly skewed to the right
> (positively skewed), so the center of the distribution is below 50%.

> **Q11.** On average is chocolate candy higher or lower ranked than
> fruit candy?

``` r
# The as.logical() function converts objects into logical values
# Here, it converts 1s and 0s into logical values (TRUE and FALSE)
# candy$winpercent accesses the winpercent column and uses the TRUE/FALSE values 
# to filter it
# It keeps only the rows where the chocolate/fruity value is TRUE
chocolate <- as.logical(candy$chocolate)
chocolate_winpercent <- 
  candy[chocolate,]$winpercent

fruit <- as.logical(candy$fruity)
fruit_winpercent <- 
  candy[fruit,]$winpercent

mean(chocolate_winpercent) > mean(fruit_winpercent)
```

    [1] TRUE

> **Answer:** Yes, chocolate candy is higher ranked than fruit candy.

> **Q11.** Is this difference statistically significant?

``` r
t.test(chocolate_winpercent, fruit_winpercent)
```

        Welch Two Sample t-test

    data:  chocolate_winpercent and fruit_winpercent
    t = 6.2582, df = 68.882, p-value = 2.871e-08
    alternative hypothesis: true difference in means is not equal to 0
    95 percent confidence interval:
     11.44563 22.15795
    sample estimates:
    mean of x mean of y 
     60.92153  44.11974 

> **Answer;** Because the p-value (2.871e-08) is less than 0.05, the
> difference is statistically significant.

# 4 Overall Candy Rankings

> **Q13.** What are the five least liked candy types in this set?

``` r
# Using base R
head(candy[order(candy$winpercent),], n=5)
```

                       chocolate fruity caramel peanutyalmondy nougat
    Nik L Nip                  0      1       0              0      0
    Boston Baked Beans         0      0       0              1      0
    Chiclets                   0      1       0              0      0
    Super Bubble               0      1       0              0      0
    Jawbusters                 0      1       0              0      0
                       crispedricewafer hard bar pluribus sugarpercent pricepercent
    Nik L Nip                         0    0   0        1        0.197        0.976
    Boston Baked Beans                0    0   0        1        0.313        0.511
    Chiclets                          0    0   0        1        0.046        0.325
    Super Bubble                      0    0   0        0        0.162        0.116
    Jawbusters                        0    1   0        1        0.093        0.511
                       winpercent
    Nik L Nip            22.44534
    Boston Baked Beans   23.41782
    Chiclets             24.52499
    Super Bubble         27.30386
    Jawbusters           28.12744

``` r
# Using dplyr
library(dplyr)
candy |> arrange(winpercent) |> head(5)
```

                       chocolate fruity caramel peanutyalmondy nougat
    Nik L Nip                  0      1       0              0      0
    Boston Baked Beans         0      0       0              1      0
    Chiclets                   0      1       0              0      0
    Super Bubble               0      1       0              0      0
    Jawbusters                 0      1       0              0      0
                       crispedricewafer hard bar pluribus sugarpercent pricepercent
    Nik L Nip                         0    0   0        1        0.197        0.976
    Boston Baked Beans                0    0   0        1        0.313        0.511
    Chiclets                          0    0   0        1        0.046        0.325
    Super Bubble                      0    0   0        0        0.162        0.116
    Jawbusters                        0    1   0        1        0.093        0.511
                       winpercent
    Nik L Nip            22.44534
    Boston Baked Beans   23.41782
    Chiclets             24.52499
    Super Bubble         27.30386
    Jawbusters           28.12744

> **Answer:** Nik L Nip, Boston Baked Beans, Chiclets, Super Bubble, and
> Jawbusters are the least liked candies.

> **Q14.** What are the top 5 all time favorite candy types out of this
> set?

``` r
# Using base R
head(candy[order(candy$winpercent, decreasing=TRUE),], n=5)
```

                              chocolate fruity caramel peanutyalmondy nougat
    Reese's Peanut Butter cup         1      0       0              1      0
    Reese's Miniatures                1      0       0              1      0
    Twix                              1      0       1              0      0
    Kit Kat                           1      0       0              0      0
    Snickers                          1      0       1              1      1
                              crispedricewafer hard bar pluribus sugarpercent
    Reese's Peanut Butter cup                0    0   0        0        0.720
    Reese's Miniatures                       0    0   0        0        0.034
    Twix                                     1    0   1        0        0.546
    Kit Kat                                  1    0   1        0        0.313
    Snickers                                 0    0   1        0        0.546
                              pricepercent winpercent
    Reese's Peanut Butter cup        0.651   84.18029
    Reese's Miniatures               0.279   81.86626
    Twix                             0.906   81.64291
    Kit Kat                          0.511   76.76860
    Snickers                         0.651   76.67378

``` r
# using dplyr
library(dplyr)
candy |> arrange(desc(winpercent)) |> head(5)
```

                              chocolate fruity caramel peanutyalmondy nougat
    Reese's Peanut Butter cup         1      0       0              1      0
    Reese's Miniatures                1      0       0              1      0
    Twix                              1      0       1              0      0
    Kit Kat                           1      0       0              0      0
    Snickers                          1      0       1              1      1
                              crispedricewafer hard bar pluribus sugarpercent
    Reese's Peanut Butter cup                0    0   0        0        0.720
    Reese's Miniatures                       0    0   0        0        0.034
    Twix                                     1    0   1        0        0.546
    Kit Kat                                  1    0   1        0        0.313
    Snickers                                 0    0   1        0        0.546
                              pricepercent winpercent
    Reese's Peanut Butter cup        0.651   84.18029
    Reese's Miniatures               0.279   81.86626
    Twix                             0.906   81.64291
    Kit Kat                          0.511   76.76860
    Snickers                         0.651   76.67378

> **Answer:** Reese’s Peanut Butter cup, Reese’s Miniatures, Twix, Kit
> Kat, and Snickers are the all time favorite candies.

> **Q15.** Make a first barplot of candy ranking based on winpercent
> values.

``` r
library(ggplot2)

ggplot(candy) + 
  aes(winpercent, rownames(candy)) +
  geom_col()
```

![](class09_files/figure-commonmark/unnamed-chunk-18-1.png)

> **Q16.** Use the reorder() function to get the bars sorted by
> winpercent.

``` r
library(ggplot2)

ggplot(candy) + 
  aes(winpercent, reorder(rownames(candy), winpercent)) +
  geom_col()
```

![](class09_files/figure-commonmark/unnamed-chunk-19-1.png)

## 4.0.1 Time to Add Some Useful Color

> Let’s setup a color vector (that signifies candy type) that we can
> then use for some future plots.

``` r
my_cols=rep("black", nrow(candy))
my_cols[as.logical(candy$chocolate)] = "chocolate"
my_cols[as.logical(candy$bar)] = "brown"
my_cols[as.logical(candy$fruity)] = "pink"
```

> Now let’s try our barplot with these colors.

``` r
ggplot(candy) + 
  aes(winpercent, reorder(rownames(candy),winpercent)) +
  geom_col(fill=my_cols) +
  ylab("")
```

![](class09_files/figure-commonmark/unnamed-chunk-21-1.png)

> **Q17.** What is the worst ranked chocolate candy?

> **Answer:** Sixlets is the worst ranked chocolate candy.

> **Q18.** What is the best ranked fruity candy?

> **Answer:** Starburst is the best ranked fruity candy.

# 5 Taking a Look at Pricepercent

> Make a plot of winpercent vs pricepercent

``` r
library(ggrepel)

# How about a plot of win vs price
ggplot(candy) +
  aes(winpercent, pricepercent, label=rownames(candy)) +
  geom_point(col=my_cols) + 
  geom_text_repel(col=my_cols, size=3.3, max.overlaps = 5)
```

![](class09_files/figure-commonmark/unnamed-chunk-22-1.png)

> **Q19.** Which candy type is the highest ranked in terms of winpercent
> for the least money - i.e. offers the most bang for your buck?

> **Answer:** Reese’s Miniatures is the highest ranked in terms of
> winpercent for the least money.

> **Q20.** What are the top 5 most expensive candy types in the dataset
> and of these which is the least popular?

> **Answer:** Nik L Nip, Nestle Smarties, Ring Pop, Hershey’s Krackel,
> and Hershey’s Milk Chocolate are the most expensive candy. Of these 5,
> Nik L Nip is the least popular.

# 6 Exploring the Correlation Structure

> The code below calculates the pairwise correlation between all
> variables and views the results with the corrplort package to plot a
> correlation matrix.

``` r
library(corrplot)
```

    corrplot 0.95 loaded

``` r
cij <- cor(candy)
corrplot(cij)
```

![](class09_files/figure-commonmark/unnamed-chunk-23-1.png)

> **Q22.** Examining this plot what two variables are anti-correlated
> (i.e. have minus values)?

> **Answer:** chocolate and fruity are anti-correlated.

> **Q23.** Use your corrplot result to make a prediction: which
> variables do you expect will have the largest contributions
> (i.e. loadings) to PC1 (i.e. drive the most separation between candies
> along the first principal component)?

> **Answer:** chocolate, fruity, and bar will have the largest
> contributions to PC1. There is a strong negative correlation between
> chocolate and fruity. chocolate is also strongly positively correlated
> with bar (and winpercent), while fruity is strongly negatively
> correlated with bar.

# 7 Principal Component Analysis

> Let’s apply PCA using the prcomp() function to our candy dataset
> remembering to set the scale=TRUE argument.

``` r
pca <- prcomp(candy, scale=TRUE)
summary(pca)
```

    Importance of components:
                              PC1    PC2    PC3     PC4    PC5     PC6     PC7
    Standard deviation     2.0788 1.1378 1.1092 1.07533 0.9518 0.81923 0.81530
    Proportion of Variance 0.3601 0.1079 0.1025 0.09636 0.0755 0.05593 0.05539
    Cumulative Proportion  0.3601 0.4680 0.5705 0.66688 0.7424 0.79830 0.85369
                               PC8     PC9    PC10    PC11    PC12
    Standard deviation     0.74530 0.67824 0.62349 0.43974 0.39760
    Proportion of Variance 0.04629 0.03833 0.03239 0.01611 0.01317
    Cumulative Proportion  0.89998 0.93832 0.97071 0.98683 1.00000

> Now we can plot our main PCA score plot of PC1 vs PC2.

``` r
plot(pca$x[,1:2])
```

![](class09_files/figure-commonmark/unnamed-chunk-25-1.png)

> We can change the plotting character and add some color:

``` r
plot(pca$x[,1:2], col=my_cols, pch=16)
```

![](class09_files/figure-commonmark/unnamed-chunk-26-1.png)

> We can make a much nicer plot with the ggplot2 package but it is
> important to note that ggplot works best when you supply an input
> data.frame that includes a separate column for each of the aesthetics
> you would like displayed in your final plot. To accomplish this we
> make a new data.frame here that contains our PCA results with all the
> rest of our candy data. We will then use this for making plots below

``` r
# Make a new data-frame with our PCA results and candy data
my_data <- cbind(candy, pca$x[,1:3])
```

``` r
p <- ggplot(my_data) + 
        aes(x=PC1, y=PC2, 
            size=winpercent/100,  
            text=rownames(my_data),
            label=rownames(my_data)) +
        geom_point(col=my_cols)

p
```

![](class09_files/figure-commonmark/unnamed-chunk-28-1.png)

> Again we can use the ggrepel package and the function
> ggrepel::geom_text_repel() to label up the plot with non overlapping
> candy names like. We will also add a title and subtitle like so:

``` r
library(ggrepel)

p + geom_text_repel(size=3.3, col=my_cols, max.overlaps = 7)  + 
  theme(legend.position = "none") +
  labs(title="Halloween Candy PCA Space",
       subtitle="Colored by type: chocolate bar (dark brown), chocolate other (light brown), 
       fruity (red), other (black)",
       caption="Data from 538")
```

![](class09_files/figure-commonmark/unnamed-chunk-29-1.png)

> If you want to see more candy labels you can change the max.overlaps
> value to allow more overlapping labels or pass the ggplot object p to
> plotly like so to generate an interactive plot that you can mouse over
> to see labels:

``` r
# The code below was commented out to render
#install.packages("plotly")
library(plotly)
```

    Attaching package: 'plotly'

    The following object is masked from 'package:ggplot2':

        last_plot

    The following object is masked from 'package:stats':

        filter

    The following object is masked from 'package:graphics':

        layout

``` r
#ggplotly(p)
```

> Let’s finish by taking a quick look at PCA our loadings. Do these make
> sense to you? Notice the opposite effects of chocolate and fruity and
> the similar effects of chocolate and bar (i.e. we already know they
> are correlated).

> **Q24.** Complete the code to generate the loadings plot above. What
> original variables are picked up strongly by PC1 in the positive
> direction? Do these make sense to you? Where did you see this
> relationship highlighted previously?

``` r
ggplot(pca$rotation) +
  aes(PC1, reorder(rownames(pca$rotation), PC1)) +
  geom_col()
```

![](class09_files/figure-commonmark/unnamed-chunk-31-1.png)

> **Answer:** fruity, pluribus, and hard are picked up strongly in the
> positive direction (with fruity having the largest positive loading).
> This makes sense. This relationship was highlighted in the corrplot
> correlation matrix. It showed strong positive correlations among
> fruity, pluribus, and hard, alongside a strong negative correlation
> between fruity and chocolate.

# 8 Summary

> **Q25.** Based on your exploratory analysis, correlation findings, and
> PCA results, what combination of characteristics appears to make a
> “winning” candy? How do these different analyses (visualization,
> correlation, PCA) support or complement each other in reaching this
> conclusion?

> **Answer:** A “winning” candy is a chocolate-based bar with additional
> textures/flavors like peanutyalmondy, caramel, or crispedricewafer.
> Exploratory data analysis/visualization showed that chocolate candies
> have a significantly higher mean winpercent (~60.9%) compared to
> fruity candies (~44.1%). Correlation analysis revealed strong positive
> correlations between winpercent and variables like chocolate, bar,
> pricepercent, and peanutyalmond, as well as a strong negative
> correlation between chocolate and fruity. Finally, PCA analysis
> separated chocolate-based candy bars (negative loadings) from
> fruity/multi-piece candies (positive loadings), aligning winpercent
> directly along the chocolate/bar axis.
