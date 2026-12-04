# Class19_Pertussis and the CMI-PB project
Yelena Wang (201249803)

- [Background](#background)
- [Case numbers from the CDC](#case-numbers-from-the-cdc)
- [CMI-PB](#cmi-pb)
- [Side-note: mworking with dates](#side-note-mworking-with-dates)
- [Joining multiple tables](#joining-multiple-tables)
- [Focus on IgG only](#focus-on-igg-only)

## Background

Pertussis (a.k.a. whooping cough) is a lung infection caused by the
bateria *B. Petussis*

Anyone of any age can become infected but it is most dangerous for
infants under 1 year old.

## Case numbers from the CDC

> Q1. Using either the archival file (pertussis.csv) or the most recent
> data on the NNDSS assign the CDC pertussis case number data to a data
> frame called cdc and use ggplot to make a plot of cases numbers over
> time. To this plot add a line for the introduction of the first
> pertussis vaccine in 1946. You can use the geom_vline() function to
> add this line. See example below.

``` r
cdc <- read.csv("pertussis.csv")

head(cdc)
```

      Year   Cases    Status
    1 1922 107,473 Finalized
    2 1923 164,191 Finalized
    3 1924 165,418 Finalized
    4 1925 152,003 Finalized
    5 1926 202,210 Finalized
    6 1927 181,411 Finalized

``` r
library(ggplot2)
library(readr)

cdc <- read.csv("pertussis.csv")
cdc$Cases <- parse_number(cdc$Cases)
```

``` r
ggplot(cdc) +
  aes(x = Year, y = Cases) +
  geom_line() +
  geom_vline(xintercept = 1946, col = "blue", linetype = "dashed") +
  labs(title = "Pertussis cases in the United States",
       x = "Year", y = "Number of cases") 
```

![](Class19_Pertussis-and-the-CMI-PB-project_files/figure-commonmark/unnamed-chunk-3-1.png)

> Q2. Using the ggplot geom_vline() function add lines to your previous
> plot for the 1992 switch to the aP vaccine (DTaP), along with the
> roll-out of “booster shots” in 2005 (Tdap). You can also add a line
> for your birthday or any other notable event that you think might be
> relevant. See example in the hint below. What do you notice about case
> numbers around these events?

``` r
ggplot(cdc) +
  aes(x = Year, y = Cases) +
  geom_line() +
  geom_vline(xintercept = 1946, col = "blue",
             ) +
  geom_vline(xintercept = 1992, col = "red",
             ) +
  geom_vline(xintercept = 2005, col = "darkgreen",
             ) +
  geom_vline(xintercept = 2003, col = "purple",
             linetype = "dashed") +
  labs(title = "Pertussis cases and vaccine introduction",
       x = "Year",
       y = "Number of cases") 
```

![](Class19_Pertussis-and-the-CMI-PB-project_files/figure-commonmark/unnamed-chunk-4-1.png)

> Q3. Describe in your own words what happened after the introduction of
> the aP vaccine? Do you have a possible explanation for the observed
> trend? Discuss this with your classmates and/or instructor

The ppertussis field field has several hypotheses for the resurgence of
pertussis including (in no particular order):

1.  more senstive PR-based testing,
2.  vaccination hesitancy
3.  bacterial evolution (escape from vaccine immunity), **warning of
    immunity** in adolescents originally primed as infants with the
    newer aP vaine as compared to the older wP vacine.

**N.B. Key Question for the field** :

\[Why does aP induced protection wane faster than wP indued protection.
What is missing and how can we add \]

## CMI-PB

The CMI-PB

The CMI-PB projet aims to help answe this big qustion by making data
about the immune response to Pertussis booster (PB) shots available.

The project website returns data via a JSON format API that we can read
with the help of the **jsonlite** package.

I can install this pakage with `install.pakages("jsonlite")`

``` r
library(jsonlite)

subject <- read_json("https://www.cmi-pb.org/api/v5_1/subject",
                     simplifyVector = TRUE)

head(subject)
```

      subject_id infancy_vac biological_sex              ethnicity  race
    1          1          wP         Female Not Hispanic or Latino White
    2          2          wP         Female Not Hispanic or Latino White
    3          3          wP         Female                Unknown White
    4          4          wP           Male Not Hispanic or Latino Asian
    5          5          wP           Male Not Hispanic or Latino Asian
    6          6          wP         Female Not Hispanic or Latino White
      year_of_birth date_of_boost      dataset
    1    1986-01-01    2016-09-12 2020_dataset
    2    1968-01-01    2019-01-28 2020_dataset
    3    1983-01-01    2016-10-10 2020_dataset
    4    1988-01-01    2016-08-29 2020_dataset
    5    1991-01-01    2016-08-29 2020_dataset
    6    1988-01-01    2016-10-10 2020_dataset

> Q4. How many aP and wP infancy vaccinated subjects are in the dataset?

``` r
table(subject$infancy_vac)
```

    aP wP 
    87 85 

> Q5. How many Male and Female subjects/patients are in the dataset?

``` r
table(subject$biological_sex)
```

    Female   Male 
       112     60 

> Q6. What is the breakdown of race and biological sex (e.g. number of
> Asian females, White males etc…)?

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

## Side-note: mworking with dates

``` r
library(lubridate)

today ()
```

    [1] "2026-12-04"

``` r
today() - mdy("06-26-2003")
```

    Time difference of 8562 days

> Q7. Using this approach determine (i) the average age of wP
> individuals, (ii) the average age of aP individuals; and (iii) are
> they significantly different?

``` r
library(dplyr)

# Age in days, then convert to years
subject$age <- today() - ymd(subject$year_of_birth)
subject$age_years <- time_length(subject$age, "years")

ap <- subject |> filter(infancy_vac == "aP")
wp <- subject |> filter(infancy_vac == "wP")
```

``` r
# (i) wP ages
summary(wp$age_years)
```

       Min. 1st Qu.  Median    Mean 3rd Qu.    Max. 
      23.92   33.92   35.92   37.57   40.92   58.92 

``` r
# (ii) aP ages
summary(ap$age_years)
```

       Min. 1st Qu.  Median    Mean 3rd Qu.    Max. 
      23.92   27.92   28.92   28.82   29.92   35.92 

``` r
# (ii) aP ages
summary(ap$age_years)
```

       Min. 1st Qu.  Median    Mean 3rd Qu.    Max. 
      23.92   27.92   28.92   28.82   29.92   35.92 

> Q8. Determine the age of all individuals at time of boost?

``` r
subject$age_at_boost <- time_length(ymd(subject$date_of_boost) - ymd(subject$year_of_birth), "years")
head(subject$age_at_boost)
```

    [1] 30.69678 51.07461 33.77413 28.65982 25.65914 28.77481

> Q9. With the help of a faceted boxplot or histogram (see below), do
> you think these two groups are significantly different?

``` r
ggplot(subject) +
  aes(time_length(age, "year"),
      fill=as.factor(infancy_vac)) +
  geom_histogram(show.legend=FALSE) +
  facet_wrap(vars(infancy_vac), nrow=2) +
  xlab("Age in years")
```

![](Class19_Pertussis-and-the-CMI-PB-project_files/figure-commonmark/unnamed-chunk-16-1.png)

Yes, the two groups are significantly different. The faceted histograms
barely overlap: wP subjects are clearly older than aP subjects, and the
t-test p-value is far below 0.05. This is expected because wP subjects
were born before the 1990s switch to the aP vaccine.

## Joining multiple tables

> Q10. Complete the code to join specimen and subject tables to make a
> new merged data frame containing all specimen records along with their
> associated subject details:

``` r
 specimen <- read_json("https://www.cmi-pb.org/api/v5_1/specimen",
                     simplifyVector = TRUE)

head(specimen)
```

      specimen_id subject_id actual_day_relative_to_boost
    1           1          1                           -3
    2           2          1                            1
    3           3          1                            3
    4           4          1                            7
    5           5          1                           11
    6           6          1                           32
      planned_day_relative_to_boost specimen_type visit
    1                             0         Blood     1
    2                             1         Blood     2
    3                             3         Blood     3
    4                             7         Blood     4
    5                            14         Blood     5
    6                            30         Blood     6

To make sense of this data and be able to ask questions that use data
from multiple tables I need to “merge” or “join” the `subjet` and
`specimen` tables together.

``` r
library(dplyr)

meta <- inner_join(subject, specimen)

head(meta)
```

      subject_id infancy_vac biological_sex              ethnicity  race
    1          1          wP         Female Not Hispanic or Latino White
    2          1          wP         Female Not Hispanic or Latino White
    3          1          wP         Female Not Hispanic or Latino White
    4          1          wP         Female Not Hispanic or Latino White
    5          1          wP         Female Not Hispanic or Latino White
    6          1          wP         Female Not Hispanic or Latino White
      year_of_birth date_of_boost      dataset        age age_years age_at_boost
    1    1986-01-01    2016-09-12 2020_dataset 14947 days  40.92266     30.69678
    2    1986-01-01    2016-09-12 2020_dataset 14947 days  40.92266     30.69678
    3    1986-01-01    2016-09-12 2020_dataset 14947 days  40.92266     30.69678
    4    1986-01-01    2016-09-12 2020_dataset 14947 days  40.92266     30.69678
    5    1986-01-01    2016-09-12 2020_dataset 14947 days  40.92266     30.69678
    6    1986-01-01    2016-09-12 2020_dataset 14947 days  40.92266     30.69678
      specimen_id actual_day_relative_to_boost planned_day_relative_to_boost
    1           1                           -3                             0
    2           2                            1                             1
    3           3                            3                             3
    4           4                            7                             7
    5           5                           11                            14
    6           6                           32                            30
      specimen_type visit
    1         Blood     1
    2         Blood     2
    3         Blood     3
    4         Blood     4
    5         Blood     5
    6         Blood     6

> Q11. Now using the same procedure join meta with titer data so we can
> further analyze this data in terms of time of visit aP/wP, male/female
> etc.

``` r
titer <- read_json("https://www.cmi-pb.org/api/v5_1/plasma_ab_titer",
                     simplifyVector = TRUE)

abdata <- inner_join(meta, titer)
dim(abdata)
```

    [1] 61956    23

``` r
head(abdata)
```

      subject_id infancy_vac biological_sex              ethnicity  race
    1          1          wP         Female Not Hispanic or Latino White
    2          1          wP         Female Not Hispanic or Latino White
    3          1          wP         Female Not Hispanic or Latino White
    4          1          wP         Female Not Hispanic or Latino White
    5          1          wP         Female Not Hispanic or Latino White
    6          1          wP         Female Not Hispanic or Latino White
      year_of_birth date_of_boost      dataset        age age_years age_at_boost
    1    1986-01-01    2016-09-12 2020_dataset 14947 days  40.92266     30.69678
    2    1986-01-01    2016-09-12 2020_dataset 14947 days  40.92266     30.69678
    3    1986-01-01    2016-09-12 2020_dataset 14947 days  40.92266     30.69678
    4    1986-01-01    2016-09-12 2020_dataset 14947 days  40.92266     30.69678
    5    1986-01-01    2016-09-12 2020_dataset 14947 days  40.92266     30.69678
    6    1986-01-01    2016-09-12 2020_dataset 14947 days  40.92266     30.69678
      specimen_id actual_day_relative_to_boost planned_day_relative_to_boost
    1           1                           -3                             0
    2           1                           -3                             0
    3           1                           -3                             0
    4           1                           -3                             0
    5           1                           -3                             0
    6           1                           -3                             0
      specimen_type visit isotype is_antigen_specific antigen        MFI
    1         Blood     1     IgE               FALSE   Total 1110.21154
    2         Blood     1     IgE               FALSE   Total 2708.91616
    3         Blood     1     IgG                TRUE      PT   68.56614
    4         Blood     1     IgG                TRUE     PRN  332.12718
    5         Blood     1     IgG                TRUE     FHA 1887.12263
    6         Blood     1     IgE                TRUE     ACT    0.10000
      MFI_normalised  unit lower_limit_of_detection
    1       2.493425 UG/ML                 2.096133
    2       2.493425 IU/ML                29.170000
    3       3.736992 IU/ML                 0.530000
    4       2.602350 IU/ML                 6.205949
    5      34.050956 IU/ML                 4.679535
    6       1.000000 IU/ML                 2.816431

> Q12. How many specimens (i.e. entries in abdata) do we have for each
> isotype?

``` r
table(abdata$isotype)
```

      IgE   IgG  IgG1  IgG2  IgG3  IgG4 
     6698  7265 11993 12000 12000 12000 

> Q. How many different antigens?

``` r
table(abdata$antigen)
```

        ACT   BETV1      DT   FELD1     FHA  FIM2/3   LOLP1     LOS Measles     OVA 
       1970    1970    6318    1970    6712    6318    1970    1970    1970    6318 
        PD1     PRN      PT     PTM   Total      TT 
       1970    6712    6712    1970     788    6318 

> Q13. Complete the following code to make a summary boxplot of Ab titer
> levels (MFI) for all antigens:

``` r
igg <- abdata |> filter(isotype == "IgG")
head(igg)
```

      subject_id infancy_vac biological_sex              ethnicity  race
    1          1          wP         Female Not Hispanic or Latino White
    2          1          wP         Female Not Hispanic or Latino White
    3          1          wP         Female Not Hispanic or Latino White
    4          1          wP         Female Not Hispanic or Latino White
    5          1          wP         Female Not Hispanic or Latino White
    6          1          wP         Female Not Hispanic or Latino White
      year_of_birth date_of_boost      dataset        age age_years age_at_boost
    1    1986-01-01    2016-09-12 2020_dataset 14947 days  40.92266     30.69678
    2    1986-01-01    2016-09-12 2020_dataset 14947 days  40.92266     30.69678
    3    1986-01-01    2016-09-12 2020_dataset 14947 days  40.92266     30.69678
    4    1986-01-01    2016-09-12 2020_dataset 14947 days  40.92266     30.69678
    5    1986-01-01    2016-09-12 2020_dataset 14947 days  40.92266     30.69678
    6    1986-01-01    2016-09-12 2020_dataset 14947 days  40.92266     30.69678
      specimen_id actual_day_relative_to_boost planned_day_relative_to_boost
    1           1                           -3                             0
    2           1                           -3                             0
    3           1                           -3                             0
    4           2                            1                             1
    5           2                            1                             1
    6           2                            1                             1
      specimen_type visit isotype is_antigen_specific antigen        MFI
    1         Blood     1     IgG                TRUE      PT   68.56614
    2         Blood     1     IgG                TRUE     PRN  332.12718
    3         Blood     1     IgG                TRUE     FHA 1887.12263
    4         Blood     2     IgG                TRUE      PT   41.38442
    5         Blood     2     IgG                TRUE     PRN  174.89761
    6         Blood     2     IgG                TRUE     FHA  246.00957
      MFI_normalised  unit lower_limit_of_detection
    1       3.736992 IU/ML                 0.530000
    2       2.602350 IU/ML                 6.205949
    3      34.050956 IU/ML                 4.679535
    4       2.255534 IU/ML                 0.530000
    5       1.370393 IU/ML                 6.205949
    6       4.438960 IU/ML                 4.679535

``` r
ggplot(igg) +
  aes(MFI_normalised, antigen) +
  geom_boxplot()
```

![](Class19_Pertussis-and-the-CMI-PB-project_files/figure-commonmark/unnamed-chunk-24-1.png)

## Focus on IgG only

``` r
igg <- abdata |>
  filter(isotype=="IgG")
```

> Q13. Complete the following code to make a summary boxplot of Ab titer
> levels (MFI) for all antigens:

``` r
igg <- abdata |> filter(isotype == "IgG")

ggplot(igg) +
  aes(MFI_normalised, antigen) +
  geom_boxplot()
```

![](Class19_Pertussis-and-the-CMI-PB-project_files/figure-commonmark/unnamed-chunk-26-1.png)

> Q14. What antigens show differences in the level of IgG antibody
> titers recognizing them over time? Why these and not others? To help
> address this question you can modify your simple boxplot code above to
> facet by visit (i.e. a proxy for the time of sample collection) and
> limit the x-axis to 0-75 MFI units.

``` r
ggplot(igg) +
  aes(MFI_normalised, antigen) +
  geom_boxplot() +
  xlim(0, 75) +
  facet_wrap(vars(visit), nrow = 2)
```

![](Class19_Pertussis-and-the-CMI-PB-project_files/figure-commonmark/unnamed-chunk-27-1.png)

> Q. Is there any obvious difference between aP and wP folks?

``` r
ggplot(igg) +
  aes(MFI_normalised, antigen, col = infancy_vac) +
  geom_boxplot()
```

![](Class19_Pertussis-and-the-CMI-PB-project_files/figure-commonmark/unnamed-chunk-28-1.png)

There is no clear difference at this level of detail for aP and wP. What
about over time - we can facet by `visit`:

``` r
ggplot(igg) +
  aes(MFI_normalised, antigen, col = infancy_vac) +
  geom_boxplot() +
  facet_wrap(vars(visit), nrow=2) +
  xlim(c(0,45))
```

![](Class19_Pertussis-and-the-CMI-PB-project_files/figure-commonmark/unnamed-chunk-29-1.png)

> Q15. Filter to pull out only two specific antigens for analysis and
> create a boxplot for each. You can chose any you like. Below I picked
> a “control” antigen (“OVA”, that is not in our vaccines) and a clear
> antigen of interest (“FIM2/3”, one of the key virulence factors
> produced by the bacterium B. pertussis).

``` r
igg |>
  filter(antigen %in% c("OVA", "PT", "FIM2/3", "FHA")) |>
  filter(visit %in% c(1:8)) |>
  ggplot() +
  aes(x = MFI_normalised,
      y = antigen,
      col = infancy_vac) +
  geom_boxplot() +
  coord_cartesian(xlim = c(0, 45)) +
  facet_wrap(vars(visit), nrow = 2)
```

![](Class19_Pertussis-and-the-CMI-PB-project_files/figure-commonmark/unnamed-chunk-30-1.png)

> Q16. What do you notice about these two antigens time courses? What
> other antigens follow this trend of FIM2/3 and why?

OVA stays low and flat across all visits since it’s a control antigen
not in the vaccine. FIM2/3 rises after the booster, peaks around visits
4–5, then declines by visits 7–8. PT and FHA follow the same trend
because, like FIM2/3, they are B. pertussis antigens included in the aP
booster, so the boost drives new IgG against them, which then wanes.

> Q17. Do you see any clear difference in aP vs. wP responses?

No clear difference — aP and wP boxes overlap heavily at every visit,
with lots of person-to-person variation.

> Q. Add a trend line with `geom_smooth()` for both aP and wP subjects?

``` r
abdata |>
  filter(dataset == "2021_dataset") |>
  filter(isotype == "IgG") |>
  filter(antigen == "PT") |>
  ggplot() +
  aes(x = planned_day_relative_to_boost,
      y = MFI_normalised,
      col = infancy_vac) +
  geom_point() +
  geom_line(aes(group = subject_id), alpha = 0.4) +
  geom_smooth(se = FALSE, linewidth = 2, span = 0.4) +
  geom_vline(xintercept = 0, linetype = "dashed") +
  geom_vline(xintercept = 14, linetype = "dashed") +
  labs(title = "2021 dataset IgG PT",
       subtitle = "Dashed lines indicate day 0 (pre-boost) and 14 (apparent peak levels)",
       x = "Day relative to boost",
       y = "Normalised MFI")
```

![](Class19_Pertussis-and-the-CMI-PB-project_files/figure-commonmark/unnamed-chunk-31-1.png)

> Q18. Make a plot of the time course of gene expression for IGHG1 gene
> (i.e. a plot of visit vs. tpm).

``` r
url <- "https://www.cmi-pb.org/api/v2/rnaseq?versioned_ensembl_gene_id=eq.ENSG00000211896.7"
rna <- read_json(url, simplifyVector = TRUE)

ssrna <- inner_join(rna, meta)
```

``` r
 ggplot(ssrna) +
  aes(visit, tpm, group = subject_id) +
  geom_point() +
  geom_line(alpha = 0.2)
```

![](Class19_Pertussis-and-the-CMI-PB-project_files/figure-commonmark/unnamed-chunk-33-1.png)

IGHG1 expression is low at early visits, spikes sharply at visit 4, then
drops back to baseline by the following visits.

> Q19.: Change your last plot to use x axis of
> planned_day_relative_to_boost and filter to include only days less
> than 100. What do you notice about the expression of this gene
> (i.e. when is it at it’s maximum level)?

``` r
ssrna |>
  filter(planned_day_relative_to_boost < 100) |>
  ggplot() +
  aes(planned_day_relative_to_boost, tpm, group = subject_id) +
  geom_point() +
  geom_line(alpha = 0.2)
```

![](Class19_Pertussis-and-the-CMI-PB-project_files/figure-commonmark/unnamed-chunk-34-1.png)

IGHG1 expression is at its maximum around day 7 after the booster. Some
subjects are still elevated at day 14, but by about day 30 expression
has dropped back to near baseline and stays low.

> Q20. Does this pattern in time match the trend of antibody titer data?
> If not, why not? What peaks first gene expression or antibody levels?

No, the timing doesn’t match exactly. Gene expression peaks first
(around day 7), while IgG antibody titers peak later (around day 14) and
stay elevated much longer, out past day 100. The IGHG1 spike reflects a
short burst of plasmablasts actively transcribing antibody genes after
the boost, and that mRNA is quickly turned over. The antibodies those
cells make are stable proteins that build up in the blood, and
long-lived plasma cells keep producing them. So expression rises and
falls quickly, while antibody levels peak later and decline slowly.
