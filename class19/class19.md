# Class 19: Pertussis and the CMI-PB Project
Josephine Alexandra (200322329)

- [1. Investigating Pertussis Cases by
  Year](#1-investigating-pertussis-cases-by-year)
- [2. A Tale of Two Vaccines (wP &
  aP)](#2-a-tale-of-two-vaccines-wp--ap)
- [3. Exploring CMI-PB Data](#3-exploring-cmi-pb-data)
  - [The CMI-PB API Returns JSON
    Data](#the-cmi-pb-api-returns-json-data)
  - [Side-Note: Working with Dates](#side-note-working-with-dates)
  - [Joining Multiple Tables](#joining-multiple-tables)
- [4. Examine IgG Ab Titer Levels](#4-examine-igg-ab-titer-levels)
- [5. Obtaining CMI-PB RNASeq Data](#5-obtaining-cmi-pb-rnaseq-data)

# 1. Investigating Pertussis Cases by Year

> **Q1.** Using either the archival file or the most recent data on the
> NNDSS assign the CDC pertussis case number data to a data frame called
> cdc and use ggplot to make a plot of cases numbers over time. To this
> plot add a line for the introduction of the first pertussis vaccine in
> 1946. You can use the geom_vline() function to add this line.

``` r
# Read the archival CSV file into a data frame called cdc
cdc <- read.csv("pertussis.csv")
```

``` r
# Convert Cases from character to numeric
cdc$Cases <- as.numeric(gsub(",", "", cdc$Cases))
```

``` r
# Create a plot of cases numbers over time with 1946 vaccine reference line
library(ggplot2)

ggplot(cdc) + 
  aes(x = Year, y = Cases) + 
  geom_point() + 
  geom_line() + 
  geom_vline(xintercept = 1946, col = "blue", linetype = "dashed") + 
  scale_y_continuous(labels = scales::label_comma()) + 
  labs(
    title = "Pertussis Cases by Year (1922-2025)", 
       x = "Year",
       y = "Number of Cases")
```

![](class19_files/figure-commonmark/unnamed-chunk-3-1.png)

# 2. A Tale of Two Vaccines (wP & aP)

> \*\*Q2. Using the ggplot geom_vline() function add lines to your
> previous plot for the 1992 switch to the aP vaccine (DTaP), along with
> the roll-out of “booster shots” in 2005 (Tdap). You can also add a
> line for your birthday or any other notable event that you think might
> be relevant. What do you notice about case numbers around these
> events?

``` r
ggplot(cdc) + 
  aes(x = Year, y = Cases) + 
  geom_point() + 
  geom_line() + 
  geom_vline(xintercept = 1946, col = "blue", linetype = "dashed") + 
  geom_vline(xintercept = 1992, col = "red", linetype = "dashed") + 
  geom_vline(xintercept = 2005, col = "darkgreen", linetype = "dashed") + 
  geom_text(x = 1946, y = 260000, label = "wP (1946)", col = "blue", 
            hjust = -0.1) +  
  geom_text(x = 1992, y = 260000, label = "aP (1992)", col = "red", 
            hjust = -0.1) +
   geom_text(x = 2005, y = 260000, label = "aP (2005)", col = "darkgreen", hjust = -0.1) +
  scale_y_continuous(labels = scales::label_comma()) + 
  labs(
    title = "Pertussis Cases by Year (1922-2025)", 
       x = "Year",
       y = "Number of Cases")
```

![](class19_files/figure-commonmark/unnamed-chunk-4-1.png)

> **Answer:** Pertussis cases drop from over 100,000-250,000 per year
> around 1946 down to near zero by the 1970s. 10-15 years after the
> switch to the aP vaccine in 1992, case numbers began increasing.
> Following the introduction of booster shots in 2005, there is a brief
> dip and then spikes (reaching nearly 50,000 cases around 2012),
> suggesting that immunity from the aP vaccine wanes faster over time
> than the wP vaccine.

> **Q3.** Describe in your own words what happened after the
> introduction of the aP vaccine? Do you have a possible explanation for
> the observed trend?

> **Answer:** After the switch from the wP to the aP vaccine in 1992,
> pertussis cases—which had been kept near zero for decades—began rising
> again after about a 10-15 year lag, leading to major outbreaks
> (reaching nearly 50,000 cases around 2012) even with booster shots
> introduced in 2005. A likely explanation for this resurgence is waning
> immunity—protection from the newer aP vaccine fades faster over time
> compared to the older wP vaccine, leaving adolescents and adults
> susceptible again. Another explanation is vaccination hesitancy—lower
> vaccination rates in certain communities reduce immunity and allow
> outbreaks to spread more easily.

# 3. Exploring CMI-PB Data

## The CMI-PB API Returns JSON Data

``` r
# Allows us to read, write and process JSON data
library(jsonlite)
```

> Let’s now read the main subject database table from the CMI-PB API.

``` r
subject <- read_json("https://www.cmi-pb.org/api/subject", simplifyVector = TRUE) 
```

``` r
head(subject, 3)
```

      subject_id infancy_vac biological_sex              ethnicity  race
    1          1          wP         Female Not Hispanic or Latino White
    2          2          wP         Female Not Hispanic or Latino White
    3          3          wP         Female                Unknown White
      year_of_birth date_of_boost      dataset
    1    1986-01-01    2016-09-12 2020_dataset
    2    1968-01-01    2019-01-28 2020_dataset
    3    1983-01-01    2016-10-10 2020_dataset

> **Q4.** How many aP and wP infancy vaccinated subjects are in the
> dataset?

``` r
table(subject$infancy_vac)
```

    aP wP 
    87 85 

> **Answer:** There are 87 aP infancy vaccinated subjects and 85 wP
> infancy vaccinated subjects.

> **Q5.** How many Male and Female subjects/patients are in the dataset?

``` r
table(subject$biological_sex)
```

    Female   Male 
       112     60 

> **Answer:** There are 112 female subjects and 60 male subjects.

> **Q6.** What is the breakdown of race and biological sex (e.g. number
> of Asian females, White males etc…)?

``` r
table(subject$race, subject$biological_sex)
```

                                               
                                                Female Male
      American Indian/Alaska Native                  0    1
      Asian                                         32   12
      Black or African American                      2    3
      More Than One Race                            15    4
      Native Hawaiian or Other Pacific Islander      1    1
      Unknown or Not Reported                       14    7
      White                                         48   32

> **Answer:** As shown above, there are 0 female American Indians/Alaska
> Natives and 1 male American Indian/Alaska Native; 32 female Asians and
> 12 male Asians; 2 female African Americans and 3 male African
> Americans; 15 females of more than one race and 4 males of more than
> one race; 1 female Native Hawaiian or Other Pacific Islander and 1
> male female Native Hawaiian or Other Pacific Islander; 14 female
> unknowns or non-reports and 7 male unknowns or non-reports; 48 female
> Whites and 32 male Whites.

## Side-Note: Working with Dates

> **Q7.** Use the ymd() function and time_length() function to determine
> (i) the average age of wP individuals, (ii) the average age of aP
> individuals; and (iii) are they significantly different?

``` r
library(lubridate)
```

    Attaching package: 'lubridate'

    The following objects are masked from 'package:base':

        date, intersect, setdiff, union

``` r
library(dplyr)
```

    Attaching package: 'dplyr'

    The following objects are masked from 'package:stats':

        filter, lag

    The following objects are masked from 'package:base':

        intersect, setdiff, setequal, union

``` r
# Calculate age in days and convert to years
subject$age <- today() - ymd(subject$year_of_birth)

# (i) Average age of wP individuals
wp <- subject |> filter(infancy_vac == "wP")
round(summary(time_length(wp$age, "years")))
```

       Min. 1st Qu.  Median    Mean 3rd Qu.    Max. 
         24      34      36      38      41      59 

``` r
# (ii) Average age of aP individuals
ap <- subject |> filter(infancy_vac == "aP")
round(summary(time_length(ap$age, "years")))
```

       Min. 1st Qu.  Median    Mean 3rd Qu.    Max. 
         24      28      29      29      30      36 

``` r
# (iii) Test if the difference in age is statistically significant
t.test(time_length(wp$age, "years"), time_length(ap$age, "years"))
```

        Welch Two Sample t-test

    data:  time_length(wp$age, "years") and time_length(ap$age, "years")
    t = 12.918, df = 104.03, p-value < 2.2e-16
    alternative hypothesis: true difference in means is not equal to 0
    95 percent confidence interval:
      7.407351 10.094058
    sample estimates:
    mean of x mean of y 
     37.57281  28.82211 

> **Answer:** As shown above, the average age of wP individuals is 38
> years and the average age of aP individuals is 29 years. The average
> ages of wP individuals vs. aP individuals are statistically
> significant because a Welch two-sample t-test gives a small p-value, p
> \< 2.2e-16, well below 0.05.

> **Q8.** Determine the age of all individuals at time of boost.

``` r
# Calculate interval between boost date and birth date, then convert to years
int <- ymd(subject$date_of_boost) - ymd(subject$year_of_birth)
age_at_boost <- time_length(int, "year")

# View the first few values and summary statistics
head(age_at_boost)
```

    [1] 30.69678 51.07461 33.77413 28.65982 25.65914 28.77481

``` r
summary(age_at_boost)
```

       Min. 1st Qu.  Median    Mean 3rd Qu.    Max. 
      18.83   21.03   25.75   26.09   29.56   51.07 

> **Answer:** The age at boost ranges from approximately 18 to 51 years
> old, with an average age of 26 years old (exact summary values shown
> in the output above).

> **Q9.** With the help of faceted boxplot or histogram, do you think
> these two groups are statistically significant?

``` r
ggplot(subject) +
  aes(time_length(age, "year"),
      fill=as.factor(infancy_vac)) +
  geom_histogram(show.legend=FALSE) +
  facet_wrap(vars(infancy_vac), nrow=2) +
  xlab("Age in years")
```

    `stat_bin()` using `bins = 30`. Pick better value `binwidth`.

![](class19_files/figure-commonmark/unnamed-chunk-13-1.png)

``` r
# Or use wilcox.test() 
x <- t.test(time_length( wp$age, "years" ),
       time_length( ap$age, "years" ))

x$p.value
```

    [1] 2.372101e-23

> **Answer:** Yes, the two groups are statistically significant. In the
> faceted histogram, the aP group is tightly clustered at younger ages
> (mostly around 25-33 years old), whereas the wP group is shifted
> toward older ages (mostly around 33-55 years old). This aligns with
> the statistically significant t-test result p \<0.05.

## Joining Multiple Tables

> Read the specimen and ab_titer tables into R and store the data as
> specimen and titer named data frames.

``` r
# Complete the API URLs...
specimen <- read_json("https://www.cmi-pb.org/api/specimen", simplifyVector = TRUE) 
titer <- read_json("https://www.cmi-pb.org/api/plasma_ab_titer", simplifyVector = TRUE) 
```

> To know whether a given specimen_id comes from an aP or wP individual
> we need to link (a.k.a. “join” or merge) our specimen and subject data
> frames. The excellent dplyr package (that we have used previously) has
> a family of join() functions that can help us with this common task:

> **Q10** Complete the code to join specimen and subject tables to make
> a new merged data frame containing all specimen records along with
> their associated subject details:

``` r
meta <- inner_join(specimen, subject)
```

    Joining with `by = join_by(subject_id)`

``` r
dim(meta)
```

    [1] 1503   14

``` r
head(meta)
```

      specimen_id subject_id actual_day_relative_to_boost
    1           1          1                           -3
    2           2          1                            1
    3           3          1                            3
    4           4          1                            7
    5           5          1                           11
    6           6          1                           32
      planned_day_relative_to_boost specimen_type visit infancy_vac biological_sex
    1                             0         Blood     1          wP         Female
    2                             1         Blood     2          wP         Female
    3                             3         Blood     3          wP         Female
    4                             7         Blood     4          wP         Female
    5                            14         Blood     5          wP         Female
    6                            30         Blood     6          wP         Female
                   ethnicity  race year_of_birth date_of_boost      dataset
    1 Not Hispanic or Latino White    1986-01-01    2016-09-12 2020_dataset
    2 Not Hispanic or Latino White    1986-01-01    2016-09-12 2020_dataset
    3 Not Hispanic or Latino White    1986-01-01    2016-09-12 2020_dataset
    4 Not Hispanic or Latino White    1986-01-01    2016-09-12 2020_dataset
    5 Not Hispanic or Latino White    1986-01-01    2016-09-12 2020_dataset
    6 Not Hispanic or Latino White    1986-01-01    2016-09-12 2020_dataset
             age
    1 14948 days
    2 14948 days
    3 14948 days
    4 14948 days
    5 14948 days
    6 14948 days

> **Q11.** Now using the same procedure join meta with titer data so we
> can further analyze this data in terms of time of visit aP/wP,
> male/female etc.

``` r
abdata <- inner_join(titer, meta)
```

    Joining with `by = join_by(specimen_id)`

``` r
dim(abdata)
```

    [1] 52576    21

> **Q12.** How many specimens (i.e. entries in abdata) do we have for
> each isotype?

``` r
table(abdata$isotype)
```

      IgE   IgG  IgG1  IgG2  IgG3  IgG4 
     6698  5389 10117 10124 10124 10124 

``` r
table(abdata$dataset)
```

    2020_dataset 2021_dataset 2022_dataset 2023_dataset 
           31520         8085         7301         5670 

> **Answer:** There are 6698 specimens for the IgE isotype, 5389 for
> IgG, 10117 for IgG1, 10124 for IgG2, 10124 for IgG3, and 10124 for
> IgG4. Running table(abdata\$dataset) shows that the most recent
> dataset (2023_dataset) has fewer rows than the earlier datasets (such
> as 2020_dataset and 2021_dataset), likely because sample collection
> and processing and data uploads for the recent dataset were still
> ongoing or included fewer subjects at the time the data was recorded.

# 4. Examine IgG Ab Titer Levels

> Now using our joined/merged/linked abdata dataset filter() for IgG
> isotype.

``` r
igg <- abdata |> filter(isotype == "IgG")
head(igg)
```

      specimen_id isotype is_antigen_specific antigen        MFI MFI_normalised
    1           1     IgG                TRUE      PT   68.56614       3.736992
    2           1     IgG                TRUE     PRN  332.12718       2.602350
    3           1     IgG                TRUE     FHA 1887.12263      34.050956
    4          19     IgG                TRUE      PT   20.11607       1.096366
    5          19     IgG                TRUE     PRN  976.67419       7.652635
    6          19     IgG                TRUE     FHA   60.76626       1.096457
       unit lower_limit_of_detection subject_id actual_day_relative_to_boost
    1 IU/ML                 0.530000          1                           -3
    2 IU/ML                 6.205949          1                           -3
    3 IU/ML                 4.679535          1                           -3
    4 IU/ML                 0.530000          3                           -3
    5 IU/ML                 6.205949          3                           -3
    6 IU/ML                 4.679535          3                           -3
      planned_day_relative_to_boost specimen_type visit infancy_vac biological_sex
    1                             0         Blood     1          wP         Female
    2                             0         Blood     1          wP         Female
    3                             0         Blood     1          wP         Female
    4                             0         Blood     1          wP         Female
    5                             0         Blood     1          wP         Female
    6                             0         Blood     1          wP         Female
                   ethnicity  race year_of_birth date_of_boost      dataset
    1 Not Hispanic or Latino White    1986-01-01    2016-09-12 2020_dataset
    2 Not Hispanic or Latino White    1986-01-01    2016-09-12 2020_dataset
    3 Not Hispanic or Latino White    1986-01-01    2016-09-12 2020_dataset
    4                Unknown White    1983-01-01    2016-10-10 2020_dataset
    5                Unknown White    1983-01-01    2016-10-10 2020_dataset
    6                Unknown White    1983-01-01    2016-10-10 2020_dataset
             age
    1 14948 days
    2 14948 days
    3 14948 days
    4 16044 days
    5 16044 days
    6 16044 days

> **Q13.** Complete the following code to make a summary boxplot of Ab
> titer levels (MFI) for all antigens:

``` r
ggplot(igg) +
  aes(MFI_normalised, antigen) +
  geom_boxplot()
```

![](class19_files/figure-commonmark/unnamed-chunk-20-1.png)

> **Q14.** What antigens show differences in the level of IgG antibody
> titers recognizing them over time? Why these and not others? To help
> address this question you can modify your simple boxplot code above to
> facet by visit (i.e. a proxy for the time of sample collection) and
> limit the x-axis to 0-75 MFI units.

``` r
ggplot(igg) +
  aes(MFI_normalised, antigen) +
  geom_boxplot() + 
    xlim(0,75) +
  facet_wrap(vars(visit), nrow=2)
```

    Warning: Removed 5 rows containing non-finite outside the scale range
    (`stat_boxplot()`).

![](class19_files/figure-commonmark/unnamed-chunk-21-1.png)

> **Answer:** The pertussis-specific vaccine antigens—specifically PT,
> PRN, FIM2/3, and FHA—show increases in IgG antibody titer levels after
> the booster (peaking around visits 4-6) before gradually declining
> over later visits. In contrast, non-pertussis control antigens such as
> OVA, DT, and TT remain low and relatively unchanged across visits.
> Pertussis antigens are targeted by the booster vaccine. Control
> antigents are not in the vaccine, so the booster doesn’t trigger an
> antibody response against it.

> We can attempt to examine differences between wP and aP here by
> setting color and/or facet values of the plot to include infancy_vac
> status (see below). However these plots tend to be rather busy and
> thus hard to interpret easily.

``` r
ggplot(igg) +
  aes(MFI_normalised, antigen, col=infancy_vac ) +
  geom_boxplot(show.legend = FALSE) + 
  facet_wrap(vars(visit), nrow=2) +
  xlim(0,75) +
  theme_bw()
```

    Warning: Removed 5 rows containing non-finite outside the scale range
    (`stat_boxplot()`).

![](class19_files/figure-commonmark/unnamed-chunk-22-1.png)

> Another version of this plot adding infancy_vac to the faceting:

``` r
igg |>
ggplot() +
  aes(MFI_normalised, antigen, col=infancy_vac ) +
  geom_boxplot(show.legend = FALSE) + 
  xlim(0,75) +
  facet_wrap(vars(infancy_vac, visit), nrow=2)
```

    Warning: Removed 5 rows containing non-finite outside the scale range
    (`stat_boxplot()`).

![](class19_files/figure-commonmark/unnamed-chunk-23-1.png)

> **Q15.** Filter to pull out only two specific antigens for analysis
> and create a boxplot for each.

``` r
igg |>
  filter(antigen %in% c("FIM2/3", "OVA")) |>
  filter(visit %in% c(1:8)) |>
  ggplot() +
    aes(x=MFI_normalised, 
        y=antigen,
        col=infancy_vac) +
  geom_boxplot(show.legend=FALSE) +
  facet_wrap(vars(visit), nrow=2) +
  theme_bw() + 
  labs(title="OVA and FIM2/3 antigen levels per visit (aP red, wP teal")
```

![](class19_files/figure-commonmark/unnamed-chunk-24-1.png)

> **Q16.** What do you notice about these two antigens time courses?
> What other antigens follow this trend of FIM2/3 and why?

> **Answer:** Over the 8 visits, FIM2/3 IgG levels rise sharply after
> the booster—peaking around visit 5 and then declining—whereas OVA
> remains flat near zero across all visits. Other pertussis vaccine
> antigens from the earlier plot, specifically PT, PRN, and FHA, follow
> this same rise-and-decline trend because they are all
> pertussis-specific vaccine antigens, while OVA is a non-pertussis
> control antigen.

> **Q17.** Do you see any clear differences in aP vs. wP responses?

> **Answer:** No, there is no clear difference between the aP and wP
> responses—both groups follow a very similar trajectory, peaking around
> visit 5 and declining afterward.

> Lets finish this section by looking at the 2021 dataset IgG PT antigen
> levels time-course:

``` r
abdata |> 
  filter(dataset == "2021_dataset") |> 
  filter(isotype == "IgG") |>
  filter(antigen == "PT") |>
  ggplot() +
    aes(x=planned_day_relative_to_boost,
        y=MFI_normalised,
        col=infancy_vac,
        group=subject_id) +
    geom_point() +
    geom_line() +
    geom_vline(xintercept=0, linetype="dashed") +
    geom_vline(xintercept=14, linetype="dashed") +
  labs(title="2021 dataset IgG PT",
       subtitle = "Dashed lines indicate day 0 (pre-boost) and 14 (apparent peak levels)")
```

![](class19_files/figure-commonmark/unnamed-chunk-25-1.png)

# 5. Obtaining CMI-PB RNASeq Data

> Let’s read available RNA-Seq data for this gene into R and investigate
> the time course of it’s gene expression values.

``` r
url <- "https://www.cmi-pb.org/api/v2/rnaseq?versioned_ensembl_gene_id=eq.ENSG00000211896.7"

rna <- read_json(url, simplifyVector = TRUE) 
```

> To facilitate further analysis we need to “join” the rna expression
> data with our metadata meta, which is itself a join of sample and
> specimen data. This will allow us to look at this genes TPM expression
> values over aP/wP status and at different visits (i.e. times):

``` r
#meta <- inner_join(specimen, subject)
ssrna <- inner_join(rna, meta)
```

    Joining with `by = join_by(specimen_id)`

> **Q18:** Make a plot of the time course of gene expression for IGHG1
> gene (i.e. a plot of visit vs. tpm).

``` r
ggplot(ssrna) +
  aes(x=visit, y=tpm, group=subject_id) +
  geom_point() +
  geom_line(alpha=0.2)
```

![](class19_files/figure-commonmark/unnamed-chunk-28-1.png)

> **Q19.** Change your last plot to use x axis of
> planned_day_relative_to_boost and filter to include only days less
> than 100. What do you notice about the expression of this gene
> (i.e. when is it at it’s maximum level)?

``` r
ssrna |> 
  filter(planned_day_relative_to_boost<100) |> 
  ggplot() + 
  aes(x=planned_day_relative_to_boost, 
      y=tpm, 
      group=subject_id, 
      col=infancy_vac) + 
  geom_point() + 
  geom_line(alpha=0.2) + 
  geom_vline(xintercept=0, linetype="dashed") + 
  geom_vline(xintercept=14, linetype="dashed")
```

![](class19_files/figure-commonmark/unnamed-chunk-29-1.png)

> **Q20.** Does this pattern in time match the trend of antibody titer
> data? If not, why not? What peaks first gene expression or antibody
> levels?

> **Answer:** No, this pattern in time does not match the trend of
> antibody titer data. Gene expression peaks first (around day 7
> post-boost), whereas IgG antibody titer levels peak later (around
> day14/visit 5). Biologically, this is because IGHG1 mRNA must be
> transcribed before translation and secretion of the IgG antibody
> proteins into the bloostream can occur.
