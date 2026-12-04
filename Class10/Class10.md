# Class10: Halloween Candy Mini-Project
Yelena Yilin Wang (201249803)

## Background

Today is nearly Halloween so lets get in the mood and analyzse dome
Halloween candy data from the website 538.

## Data Import

538 make their “match-up” data available as a CSV file that we can read
into R:

``` r
download.file("https://raw.githubusercontent.com/fivethirtyeight/data/master/candy-power-ranking/candy-data.csv",
              destfile = "candy-data.csv")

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

> Q1. How many different candy types are in this dataset?

``` r
nrow(candy)
```

    [1] 85

There are 85 different candy types in this dataset.

> Q2. How many fruity candy types are in the dataset?

``` r
sum(candy$fruity)
```

    [1] 38

38 of them are fruity.

> Q3. What is your favorite candy (other than Twix) in the dataset and
> what is it’s winpercent value?

``` r
candy["Haribo Gold Bears", ]$winpercent
```

    [1] 57.11974

Haribo Gold Bears has a winpercent of about 57.12%.

> Q4. What is the winpercent value for “Kit Kat”?

``` r
candy["Kit Kat", ]$winpercent
```

    [1] 76.7686

Kit Kat’s winpercent is about 76.77%.

> Q5. What is the winpercent value for “Tootsie Roll Snack Bars”? \##
> Exploratory Analysis

``` r
candy["Tootsie Roll Snack Bars", ]$winpercent
```

    [1] 49.6535

Tootsie Roll Snack Bars’ winpercent is about 49.65%.

``` r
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

> Q6. Is there any variable/column that looks to be on a different scale
> to the majority of the other columns in the dataset?

The winpercent column is on a different scale, 0 to 100, mean about
50.3, from the other columns, which are 0/1 indicators or 0 to 1
proportions.

> Q7. What do you think a zero and one represent for the
> candy\$chocolate column?

A 1 in candy\$chocolate means the candy contains chocolate and a 0 means
it does not.

## Some Interesting Plots

> Q8. Plot a histogram of winpercent values using both base R and
> ggplot2.

``` r
hist(candy$winpercent)
```

![](Class10_files/figure-commonmark/unnamed-chunk-8-1.png)

``` r
library(ggplot2)
ggplot(candy) +
  aes(winpercent) +
  geom_histogram(binwidth = 10, col = "pink", fill = "lightblue")
```

![](Class10_files/figure-commonmark/unnamed-chunk-9-1.png)

> Q9. Is the distribution of winpercent values symmetrical?

``` r
summary(candy$winpercent)
```

       Min. 1st Qu.  Median    Mean 3rd Qu.    Max. 
      22.45   39.14   47.83   50.32   59.86   84.18 

No, it’s not perfectly symmetrical. It is slightly right-skewed, since
the mean (about 50.3) is a bit larger than the median (about 47.8).

> Q10. Is the center of the distribution above or below 50%?

``` r
median(candy$winpercent)
```

    [1] 47.82975

Below 50%. The median, which is the better measure of center for a
skewed distribution, is about 47.8.

> Q11. On average is chocolate candy higher or lower ranked than fruit
> candy?

``` r
choc <- candy$winpercent[as.logical(candy$chocolate)]
fruit <- candy$winpercent[as.logical(candy$fruity)]
mean(choc)
```

    [1] 60.92153

``` r
mean(fruit)
```

    [1] 44.11974

On average chocolate candy is higher ranked than fruit candy.

> Q12. Is this difference statistically significant?

``` r
t.test(choc, fruit)
```

        Welch Two Sample t-test

    data:  choc and fruit
    t = 6.2582, df = 68.882, p-value = 2.871e-08
    alternative hypothesis: true difference in means is not equal to 0
    95 percent confidence interval:
     11.44563 22.15795
    sample estimates:
    mean of x mean of y 
     60.92153  44.11974 

Yes, the difference is statistically significant. The Welch t-test gives
p ≈ 2.9e-08, far below 0.05.

> Q13. What are the five least liked candy types in this set?

``` r
head(candy[order(candy$winpercent), ], n = 5)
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

Nik L Nip, Boston Baked Beans, Chiclets, Super Bubble and Jawbusters are
the five least liked candy types in this set.

> Q14. What are the top 5 all time favorite candy types out of this set?

``` r
head(candy[order(candy$winpercent, decreasing = TRUE), ], n = 5)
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

Reese’s Peanut Butter cup, Reese’s Miniatures, Twix, Kit Kat and
Snickers are the top 5 all time favorite candy types out of this set.

## Overall Candy Rankings

> Q15. Make a first barplot of candy ranking based on winpercent values.

``` r
library(ggplot2)

ggplot(candy) +
  aes(winpercent, 
      reorder(rownames(candy), winpercent)) +
  geom_col()
```

![](Class10_files/figure-commonmark/unnamed-chunk-16-1.png)

Design my own color vector

``` r
my_cols <- rep("black", nrow(candy))
my_cols[as.logical(candy$chocolate)] <- "chocolate"
my_cols[as.logical(candy$bar)] <- "brown"
my_cols[as.logical(candy$fruity)] <- "pink"
my_cols
```

     [1] "brown"     "brown"     "black"     "black"     "pink"      "brown"    
     [7] "brown"     "black"     "black"     "pink"      "brown"     "pink"     
    [13] "pink"      "pink"      "pink"      "pink"      "pink"      "pink"     
    [19] "pink"      "black"     "pink"      "pink"      "chocolate" "brown"    
    [25] "brown"     "brown"     "pink"      "chocolate" "brown"     "pink"     
    [31] "pink"      "pink"      "chocolate" "chocolate" "pink"      "chocolate"
    [37] "brown"     "brown"     "brown"     "brown"     "brown"     "pink"     
    [43] "brown"     "brown"     "pink"      "pink"      "brown"     "chocolate"
    [49] "black"     "pink"      "pink"      "chocolate" "chocolate" "chocolate"
    [55] "chocolate" "pink"      "chocolate" "black"     "pink"      "chocolate"
    [61] "pink"      "pink"      "chocolate" "pink"      "brown"     "brown"    
    [67] "pink"      "pink"      "pink"      "pink"      "black"     "black"    
    [73] "pink"      "pink"      "pink"      "chocolate" "chocolate" "brown"    
    [79] "pink"      "brown"     "pink"      "pink"      "pink"      "black"    
    [85] "chocolate"

``` r
#my_cols
```

``` r
library(ggplot2)

ggplot(candy) +
  aes(winpercent, 
      reorder(rownames(candy), winpercent)) +
  geom_col(fill=my_cols) +
  ylab("")
```

![](Class10_files/figure-commonmark/unnamed-chunk-18-1.png)

``` r
ggsave(filename = "barplot.png", 
       height = 30,width = 15, units = "cm")
```

![](barplot.png) \> Q17. What is the worst ranked chocolate candy?

Sixlets

> Q18. What is the best ranked fruity candy?

Nik L Nip

Plot of winpercent vs pricepercent - what is best candy to buy for
trick-or-treat?

``` r
my_cols[as.logical(candy$fruity)] <- "red"

ggplot(candy) +
  aes(winpercent, pricepercent, 
      labels=row.names(candy)) + 
  geom_point(col=my_cols) +
  geom_text()
```

![](Class10_files/figure-commonmark/unnamed-chunk-20-1.png)

``` r
library(ggrepel)

ggplot(candy) +
  aes(winpercent, pricepercent, 
      labels=row.names(candy)) + 
  geom_point(col=my_cols) +
  geom_text_repel(col=my_cols, max.overlaps = 7)
```

![](Class10_files/figure-commonmark/unnamed-chunk-21-1.png)

> Q19. Which candy type is the highest ranked in terms of winpercent for
> the least money - i.e. offers the most bang for your buck?

``` r
ord <- order(candy$winpercent / candy$pricepercent, decreasing = TRUE)
head(candy[ord, c("winpercent", "pricepercent")], n = 5)
```

                         winpercent pricepercent
    Tootsie Roll Midgies   45.73675        0.011
    Pixie Sticks           37.72234        0.023
    Fruit Chews            43.08892        0.034
    Dum Dums               39.46056        0.034
    Strawberry bon bons    34.57899        0.058

> Q20. What are the top 5 most expensive candy types in the dataset and
> of these which is the least popular?

``` r
ord <- order(candy$pricepercent, decreasing = TRUE)
head(candy[ord, c("pricepercent", "winpercent")], n = 5)
```

                             pricepercent winpercent
    Nik L Nip                       0.976   22.44534
    Nestle Smarties                 0.976   37.88719
    Ring pop                        0.965   35.29076
    Hershey's Krackel               0.918   62.28448
    Hershey's Milk Chocolate        0.918   56.49050

## Correlation Analysis

``` r
library(corrplot)
```

    corrplot 0.95 loaded

``` r
cij <- cor(candy)
corrplot(cij)
```

![](Class10_files/figure-commonmark/unnamed-chunk-24-1.png)

``` r
#corrplot(cij)
```

> Q22. Examining this plot what two variables are anti-correlated
> (i.e. have minus values)?

Chocolate and fruity are anti-correlated. That’s the darkest red dot on
the plot, so they’re basically opposites. A candy that’s chocolatey
usually isn’t fruity. Bar and pluribus are also negatively correlated.
Bars usually aren’t a bunch of little pieces in a bag.

> Q23. Use your corrplot result to make a prediction: which variables do
> you expect will have the largest contributions (i.e. loadings) to PC1
> (i.e., drive the most separation between candies along the first
> principal component)?

I think chocolate and fruity will have the biggest loadings on PC1,
pointing in opposite directions. They have the strongest relationship in
the corrplot, so they should drive most of the separation between
candies. Stuff that goes with chocolate (bar, winpercent, pricepercent)
should load on the chocolate side, and pluribus should load on the
fruity side.

## Principal Component Analysis

``` r
pca <- prcomp(candy,scale=TRUE)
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

A score plot of my PCA results

``` r
ggplot(pca$x) +
  aes(PC1,PC2, labels=row.names(pca$x)) +
  geom_point(col=my_cols) +
  geom_text_repel(col=my_cols)
```

![](Class10_files/figure-commonmark/unnamed-chunk-26-1.png)

``` r
my_data <- cbind(candy, pca$x)

p <- ggplot(my_data) +
  aes(x = PC1, y = PC2,
      size = winpercent/100,
      text = rownames(my_data),
      label = rownames(my_data)) +
  geom_point(col = my_cols)

p
```

![](Class10_files/figure-commonmark/unnamed-chunk-27-1.png)

And a nicer version with a plot title, subtitle, caption and point size
scalled by `winpercent`…

> Q24. Complete the code to generate the “Halloween Candy PCA Space Map”
> above. Be sure to have legable labels along with a plot title and
> subtitle:

``` r
p + geom_text_repel(size = 3.3, col = my_cols, max.overlaps = 7) +
  theme(legend.position = "none") +
  labs(title = "Halloween Candy PCA Space",
       subtitle = "Colored by type: chocolate bar (dark brown), chocolate other (light brown), fruity (red), other (black)",
       caption = "Data from 538")
```

![](Class10_files/figure-commonmark/unnamed-chunk-28-1.png)

``` r
library(plotly)
ggplotly(p)
```

``` r
ggplot(pca$rotation) +
  aes(PC1, 
      reorder(rownames(pca$rotation), PC1), 
      fill=PC1) +
  geom_col()
```

![](Class10_files/figure-commonmark/unnamed-chunk-30-1.png)

> Q25. Complete the code to generate the loadings plot above. What
> original variables are picked up strongly by PC1 in the positive
> direction? Do these make sense to you? Where did you see this
> relationship highlighted previously?

Fruity, pluribus, and hard are picked up strongly by PC1 in the positive
direction. This makes sense because they’re the opposite of the
chocolate stuff. Chocolate, bar, winpercent, and pricepercent all go in
the negative direction, which matches what I guessed in Q23. I saw this
in the corrplot, where chocolate and fruity were dark red
(anti-correlated), and chocolate and bar were blue (positively
correlated).

> Q26. Based on your exploratory analysis, correlation findings, and PCA
> results, what combination of characteristics appears to make a
> “winning” candy? How do these different analyses (visualization,
> correlation, PCA) support or complement each other in reaching this
> conclusion?

A winning candy looks like it’s chocolatey, probably a bar, and a bit
more expensive, maybe with peanuts or almonds, caramel, or nougat. In
the exploratory part, chocolate candy had a much higher average
winpercent than fruity candy (60.9 vs 44.1), and the top candies like
Reese’s, Twix, and Kit Kat are all chocolate. The corrplot backed this
up, since winpercent was positively correlated with chocolate, bar, and
pricepercent and negatively correlated with fruity. PCA then summed it
all up in one axis. PC1 separates chocolate/bar/winpercent on one side
from fruity/pluribus/hard on the other, and the PCA plot shows the
chocolate candies clustered together away from the fruity ones. So the
plots showed the pattern, the correlations measured it, and PCA combined
it into one picture.

## Mystery Data Set Analysis

``` r
m <- read.csv("mystery.csv")
head(m)
```

         x    y    z
    1 40.6 28.3 -1.1
    2 40.1 30.4 -1.1
    3 40.7 31.1 -1.1
    4 42.0 30.4 -1.1
    5 43.5 28.3 -1.1
    6 37.5 28.3 14.5

``` r
p <- prcomp(m)
```

``` r
ggplot(p$x) +
  aes(PC1, PC2) +
  geom_point()
```

![](Class10_files/figure-commonmark/unnamed-chunk-33-1.png)

> Q27. Hmm… can you tell what the mystery dataset represents from this
> 3D plot? Hint: It is something that goes well with chocolate in
> Barry’s opnion.

It is a teapot.

> Q28. What percentage of the total variance is captured by the first
> two principal components together? Does this seem like enough to get a
> meaningful 2D representation of a 3D object?

``` r
cij <- cov(m)
ans <- eigen(cij)
eigenval <- ans$values
eigenvec <- ans$vectors
round(cumsum(eigenval) / sum(eigenval) * 100, 2)
```

    [1]  61.18  83.49 100.00

The first two principal components together capture about 83.49% of the
total variance. That seems like enough to get a meaningful 2D picture of
a 3D object, since only about 16.5% is left for the third PC.

> Q29. What is the mystery dataset? Does it make sense that PCA was able
> to recover a recognizable 2D view from 3D data? What has been “lost”
> in the reduction from 3D to 2D?

``` r
scores <- as.matrix(m) %*% eigenvec[, 1:2]
colnames(scores) <- c("PC1", "PC2")

ggplot(as.data.frame(scores)) +
  aes(PC1, -PC2) +
  geom_point()
```

![](Class10_files/figure-commonmark/unnamed-chunk-35-1.png)

The mystery dataset is a teapot. It makes sense that PCA was able to
recover a recognizable 2D view, because PC1 and PC2 capture the
directions where the shape spreads out the most (about 83.5% of the
variance), so the body, spout, handle, and lid all still show up. What
got lost is the third dimension (depth, PC3, about 16.5% of the
variance), so we can’t tell how far in or out the points are, and points
at different depths in 3D can overlap in the 2D plot.

> Q30. Do the results from prcomp() match your manual eigen
> decomposition? The scores may differ in sign (direction) — this is
> normal and does not affect interpretation. Why do you think this is?

``` r
p <- prcomp(m)
summary(p)
```

    Importance of components:
                               PC1     PC2     PC3
    Standard deviation     45.2846 27.3418 23.5246
    Proportion of Variance  0.6118  0.2230  0.1651
    Cumulative Proportion   0.6118  0.8349  1.0000

``` r
ggplot(p$x) +
  aes(PC1, PC2) +
  geom_point(size=2, col="steelblue", alpha=0.5) +
  labs(title="Mystery dataset: PCA projection",
       subtitle="3D structure recovered in 2D") +
  theme_bw()
```

![](Class10_files/figure-commonmark/unnamed-chunk-37-1.png)

Yes, the results from prcomp() match my manual eigen decomposition,
except the plot is flipped. The teapot has the same shape and the same
spread, but the spout and handle are on opposite sides compared to the
manual plot. This happens because an eigenvector can point in either
direction (v and -v are both valid), so the sign of PC1 and PC2 can come
out flipped depending on the method. Both directions give the same axis
and the same variance, so a flipped sign just mirrors the picture and
doesn’t change the interpretation.
