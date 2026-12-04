# Class08: Breast Cancer Mini-Project
Yelena Yilin Wang (201249803)

## Background

The goal of this mini-projet is for you to explore a complete analysis
using the unsupervised learning mehtods overed in class.

Today we will analyze a biopsy data-set from fine needle aspirations
(FNA) of breast mass.

## Data Import

This data is made available as a SV file for download. We can read it
with `read.csv()`:

``` r
wisc.df <- read.csv("WisconsinCancer.csv", row.names = 1)
```

remove the first `diagnosis` column from the data that we will actually
analyze, here we store it as a wee vector for later.

``` r
diagnosis <- wisc.df$diagnosis 
wisc.data <- wisc.df[,-1]
```

## Explorartory Analysis

> Q1 - Q3 here

> Q1. How many observations are in this dataset?

``` r
nrow(wisc.data)
```

    [1] 569

> Q2. How many of the observations have a malignant diagnosis?

``` r
sum(wisc.df$diagnosis == "M")
```

    [1] 212

> Q3. How many variables/features in the data are suffixed with \_mean?

``` r
length(grep("_mean", colnames(wisc.data)))
```

    [1] 10

## Principal Component Analysis (PCA)

The main function for PCA in base R is called `prcomp()`

We need to scale our data before PCA and we can do this by setting the
`scale=TRUE` input argument:

``` r
wisc.pr <- prcomp(wisc.data, scale=T)
```

> Q4. From your results, what proportion of the original variance is
> captured by the first principal component (PC1)?

PC1 captures 44.27% of the original variance.

> Q5. How many principal components (PCs) are required to describe at
> least 70% of the original variance in the data?

3 PCs are required (cumulative proportion 0.72636).

> Q6. How many principal components (PCs) are required to describe at
> least 90% of the original variance in the data?

7 PCs are required (cumulative proportion 0.91010).

``` r
summary(wisc.pr)
```

    Importance of components:
                              PC1    PC2     PC3     PC4     PC5     PC6     PC7
    Standard deviation     3.6444 2.3857 1.67867 1.40735 1.28403 1.09880 0.82172
    Proportion of Variance 0.4427 0.1897 0.09393 0.06602 0.05496 0.04025 0.02251
    Cumulative Proportion  0.4427 0.6324 0.72636 0.79239 0.84734 0.88759 0.91010
                               PC8    PC9    PC10   PC11    PC12    PC13    PC14
    Standard deviation     0.69037 0.6457 0.59219 0.5421 0.51104 0.49128 0.39624
    Proportion of Variance 0.01589 0.0139 0.01169 0.0098 0.00871 0.00805 0.00523
    Cumulative Proportion  0.92598 0.9399 0.95157 0.9614 0.97007 0.97812 0.98335
                              PC15    PC16    PC17    PC18    PC19    PC20   PC21
    Standard deviation     0.30681 0.28260 0.24372 0.22939 0.22244 0.17652 0.1731
    Proportion of Variance 0.00314 0.00266 0.00198 0.00175 0.00165 0.00104 0.0010
    Cumulative Proportion  0.98649 0.98915 0.99113 0.99288 0.99453 0.99557 0.9966
                              PC22    PC23   PC24    PC25    PC26    PC27    PC28
    Standard deviation     0.16565 0.15602 0.1344 0.12442 0.09043 0.08307 0.03987
    Proportion of Variance 0.00091 0.00081 0.0006 0.00052 0.00027 0.00023 0.00005
    Cumulative Proportion  0.99749 0.99830 0.9989 0.99942 0.99969 0.99992 0.99997
                              PC29    PC30
    Standard deviation     0.02736 0.01153
    Proportion of Variance 0.00002 0.00000
    Cumulative Proportion  1.00000 1.00000

> Q7. What stands out to you about this plot? Is it easy or difficult to
> understand? Why?

``` r
biplot(wisc.pr)
```

![](Class08_files/figure-commonmark/unnamed-chunk-8-1.png)

The plot is very diffiult to understand. With 569 observations and 30
variables, everything looks very crowded.

# Scatter plot observations by components 1 and 2

``` r
library(ggplot2)
```

``` r
ggplot(wisc.pr$x) +
  aes(PC1, PC2, col=diagnosis) +
  geom_point()
```

![](Class08_files/figure-commonmark/unnamed-chunk-10-1.png)

> Q8. Generate a similar plot for principal components 1 and 3. What do
> you notice about these plots?

``` r
ggplot(wisc.pr$x) +
  aes(PC1, PC3, col=diagnosis) +
  geom_point()
```

![](Class08_files/figure-commonmark/unnamed-chunk-11-1.png)

> Q9. For the first principal component, what is the component of the
> loading vector (i.e. wisc.pr\$rotation\[,1\]) for the feature
> concave.points_mean? This tells us how much this original feature
> contributes to the first PC. Are there any features with larger
> contributions than this one?

``` r
wisc.pr$rotation["concave.points_mean", 1]
```

    [1] -0.2608538

``` r
sort(wisc.pr$rotation[, 1])
```

        concave.points_mean          concavity_mean    concave.points_worst 
                -0.26085376             -0.25840048             -0.25088597 
           compactness_mean         perimeter_worst         concavity_worst 
                -0.23928535             -0.23663968             -0.22876753 
               radius_worst          perimeter_mean              area_worst 
                -0.22799663             -0.22753729             -0.22487053 
                  area_mean             radius_mean            perimeter_se 
                -0.22099499             -0.21890244             -0.21132592 
          compactness_worst               radius_se                 area_se 
                -0.21009588             -0.20597878             -0.20286964 
          concave.points_se          compactness_se            concavity_se 
                -0.18341740             -0.17039345             -0.15358979 
            smoothness_mean           symmetry_mean fractal_dimension_worst 
                -0.14258969             -0.13816696             -0.13178394 
           smoothness_worst          symmetry_worst           texture_worst 
                -0.12795256             -0.12290456             -0.10446933 
               texture_mean    fractal_dimension_se  fractal_dimension_mean 
                -0.10372458             -0.10256832             -0.06436335 
                symmetry_se              texture_se           smoothness_se 
                -0.04249842             -0.01742803             -0.01453145 

The loading of `concave.points_mean` on PC1 is -0.26085376.No feature
has a larger contribution (in magnitude).

## Clustering

Regular Hierarchical Clustering on the original data is really not
helpful…

``` r
d <- dist(scale(wisc.data))
wisc.hc <- hclust(d)
plot(wisc.hc)
```

![](Class08_files/figure-commonmark/unnamed-chunk-13-1.png)

> Q10. Using the plot() and abline() functions, what is the height at
> which the clustering model has 4 clusters?

``` r
plot(wisc.hc)
abline(h=19, col = "red", lty = 2)
```

![](Class08_files/figure-commonmark/unnamed-chunk-14-1.png)

The clustering model has 4 clusters at a height of about 19.

## Combining methods

So far, we have tried PCA and hierarchical lustering seperately. Now
let’s combine them: cluster on the PC scores instead of the original 30
features.

Why might this help? PCA fouses on the diretions of
greatestvariance-potentially giving the clustering algorithm a cleaner
signal to work with.

``` r
d <- dist(wisc.pr$x[,1:2])
wisc.pr.hclust <- hclust (d, method="ward.D2")
plot(wisc.pr.hclust, labels=F)
```

![](Class08_files/figure-commonmark/unnamed-chunk-15-1.png)

``` r
grps <- cutree(wisc.pr.hclust, k=2)
```

How many do I have in each cluster?

``` r
table(grps)
```

    grps
      1   2 
    195 374 

> Q13. How well does the newly created hclust model with two clusters
> separate out the two “M” and “B” diagnoses?

``` r
table(diagnosis)
```

    diagnosis
      B   M 
    357 212 

We can get a “cross-table” by asking table to look at both vectors:

``` r
table(diagnosis, grps)
```

             grps
    diagnosis   1   2
            B  18 339
            M 177  35

TP:177 FP: 18 TN: 339 FN: 35

Sensitivity: TP/(TP+FN) Specificity: TN/(TN+FP)

> Q14. How well do the hierarchical clustering models you created in the
> previous sections (i.e. without first doing PCA) do in terms of
> separating the diagnoses? Again, use the table() function to compare
> the output of each model (wisc.hclust.clusters and
> wisc.pr.hclust.clusters) with the vector containing the actual
> diagnoses.

``` r
grps2 <- cutree(wisc.hc, k=2)
```

``` r
table(diagnosis, grps2)
```

             grps2
    diagnosis   1   2
            B 357   0
            M 210   2

Without PCA, the clustering is doing not well.

## Predicting

``` r
url <- "https://tinyurl.com/new-samples-CSV"
new <- read.csv(url)
npc <- predict(wisc.pr, newdata=new)
npc
```

               PC1       PC2        PC3        PC4       PC5        PC6        PC7
    [1,]  2.576616 -3.135913  1.3990492 -0.7631950  2.781648 -0.8150185 -0.3959098
    [2,] -4.754928 -3.009033 -0.1660946 -0.6052952 -1.140698 -1.2189945  0.8193031
                PC8       PC9       PC10      PC11      PC12      PC13     PC14
    [1,] -0.2307350 0.1029569 -0.9272861 0.3411457  0.375921 0.1610764 1.187882
    [2,] -0.3307423 0.5281896 -0.4855301 0.7173233 -1.185917 0.5893856 0.303029
              PC15       PC16        PC17        PC18        PC19       PC20
    [1,] 0.3216974 -0.1743616 -0.07875393 -0.11207028 -0.08802955 -0.2495216
    [2,] 0.1299153  0.1448061 -0.40509706  0.06565549  0.25591230 -0.4289500
               PC21       PC22       PC23       PC24        PC25         PC26
    [1,]  0.1228233 0.09358453 0.08347651  0.1223396  0.02124121  0.078884581
    [2,] -0.1224776 0.01732146 0.06316631 -0.2338618 -0.20755948 -0.009833238
                 PC27        PC28         PC29         PC30
    [1,]  0.220199544 -0.02946023 -0.015620933  0.005269029
    [2,] -0.001134152  0.09638361  0.002795349 -0.019015820

``` r
plot(wisc.pr$x[,1:2], col=grps)
points(npc[,1], npc[,2], col="blue", pch=16, cex=3)
text(npc[,1], npc[,2], c(1,2), col="white")
```

![](Class08_files/figure-commonmark/unnamed-chunk-23-1.png)

> Q16. Which of these new patients should we prioritize for follow up
> based on your results?

Patient 2.
