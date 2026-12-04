# Class07_Hands on with Principal Component Analysis (PCA)
Yelena Yilin Wang (201249803)

## Background

Today we will explore some unsupervised machine learning methods that
are very popular in bioinformatics, including clustering and
dimensionality reduction methods.

## K-means clustering

The main function in “base R” for K-means is called `kmeans()`.

Before going to deep let’s make up some data to luster where we know
what the answer should be. For this we can use the `rnorm` function

``` r
rnorm(10)
```

     [1]  2.61340034 -1.74603677 -0.28270344 -0.51426183 -0.05558828 -0.86368930
     [7]  0.11451291  0.19380554  1.12275491 -0.34016220

``` r
hist(rnorm(10000))
```

![](Class07_files/figure-commonmark/unnamed-chunk-2-1.png)

> Q. Return 30 numbers centered at +3 and another 30 centered at -3:

``` r
x <- c(rnorm(30, mean=3),
       rnorm(30, mean=-3))

z <- cbind(x=x,y=rev(x))
plot(z)
```

![](Class07_files/figure-commonmark/unnamed-chunk-3-1.png)

``` r
k <- kmeans(z, centers=2)
k
```

    K-means clustering with 2 clusters of sizes 30, 30

    Cluster means:
              x         y
    1  3.065923 -2.652183
    2 -2.652183  3.065923

    Clustering vector:
     [1] 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 2 2 2 2 2 2 2 2
    [39] 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2

    Within cluster sum of squares by cluster:
    [1] 55.81718 55.81718
     (between_SS / total_SS =  89.8 %)

    Available components:

    [1] "cluster"      "centers"      "totss"        "withinss"     "tot.withinss"
    [6] "betweenss"    "size"         "iter"         "ifault"      

> Q. How do you get at the main clustin result (i.e. the “clustering
> vector” a.k.a. “membership vecotr” or “cluster” )

``` r
k$cluster
```

     [1] 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 2 2 2 2 2 2 2 2
    [39] 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2

> Q. Make a results figure showing our data colored by cluster
> membership and bonus points add the cluster enters in a different
> color

``` r
plot(z, col=k$cluster)
points(k$centers, col="purple", pch=15, cex=2)
```

![](Class07_files/figure-commonmark/unnamed-chunk-6-1.png)

> Q. Run K-means and cluster into 4 grps and show the results figure as
> above.

``` r
k <- kmeans (z,centers=4)
k$cluster
```

     [1] 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 4 2 1 3 1 3 1 2 3
    [39] 3 1 2 2 1 3 3 1 3 2 2 3 1 3 2 1 3 1 1 1 2 2

``` r
plot(z, col=k$cluster)
points(k$centers, col="purple", pch=15, cex=2)
```

![](Class07_files/figure-commonmark/unnamed-chunk-7-1.png)

> Q. Run kmeans with different values `centers` between 1 and 10

``` r
ans<- NULL

for(i in 1:10){
  #cat(i, "\n")
  k <- kmeans(z,centers=i)
  ans <- c(ans,k$tot.withinss)
}
```

``` r
plot(ans, typ="o")
```

![](Class07_files/figure-commonmark/unnamed-chunk-9-1.png)

## Hierarchical Clustering

The main function for Hierarchical Clustering in base R is called
`hlust()`

This function does not take our “raw” data for clustering rather you mus
provide it with “distance matrix” computed from your data.

``` r
d <- dist(z)
hc <- hclust(d)
hc 
```

    Call:
    hclust(d = d)

    Cluster method   : complete 
    Distance         : euclidean 
    Number of objects: 60 

``` r
plot(hc)
abline (h=8, col="red")
```

![](Class07_files/figure-commonmark/unnamed-chunk-11-1.png)

we can “cut” our tree at a given height to yield groupings
(i.e. clusters). In R ewe do this with the `cutree()`

``` r
cutree(hc, h=8)
```

     [1] 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 2 2 2 2 2 2 2 2
    [39] 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2

We can also run `cutree()` with `k=2` instaed of a give `h=` height
value

``` r
grps <- cutree (hc, k=2)
grps
```

     [1] 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 2 2 2 2 2 2 2 2
    [39] 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2

## Principal Component Analysis (PCA)

Here we play with some silly data on the unhelathy eating habits of
folks from the UK.

## Data import

``` r
url <- "https://tinyurl.com/UK-foods"
x <- read.csv(url, row.names = 1)
x
```

                        England Wales Scotland N.Ireland
    Cheese                  105   103      103        66
    Carcass_meat            245   227      242       267
    Other_meat              685   803      750       586
    Fish                    147   160      122        93
    Fats_and_oils           193   235      184       209
    Sugars                  156   175      147       139
    Fresh_potatoes          720   874      566      1033
    Fresh_Veg               253   265      171       143
    Other_Veg               488   570      418       355
    Processed_potatoes      198   203      220       187
    Processed_Veg           360   365      337       334
    Fresh_fruit            1102  1137      957       674
    Cereals                1472  1582     1462      1494
    Beverages                57    73       53        47
    Soft_drinks            1374  1256     1572      1506
    Alcoholic_drinks        375   475      458       135
    Confectionery            54    64       62        41

``` r
barplot(as.matrix(x), beside=F, col=rainbow(nrow(x)))
```

![](Class07_files/figure-commonmark/unnamed-chunk-15-1.png)

A plot that is somewhat useful is a pairs plot.

``` r
pairs(x, col=rainbow(nrow(x)), pch=16)
```

![](Class07_files/figure-commonmark/unnamed-chunk-16-1.png)

For a heatmap we can use the **pheatmap** package and install it with
`install.packages("pheatmap")`.

``` r
library(pheatmap)

pheatmap(x)
```

![](Class07_files/figure-commonmark/unnamed-chunk-17-1.png)

## PCA to the resue

The main function in “base R” for PCA is called `prcomp()`

For this function we will want to take the transpose of our data so we
analyze the foods.

``` r
pca <- prcomp(t(x))
```

We can see how well our Ps are doing:

``` r
 summary(pca)
```

    Importance of components:
                                PC1      PC2      PC3       PC4
    Standard deviation     324.1502 212.7478 73.87622 2.921e-14
    Proportion of Variance   0.6744   0.2905  0.03503 0.000e+00
    Cumulative Proportion    0.6744   0.9650  1.00000 1.000e+00

``` r
library(ggplot2)
```

let’s make our main PC plot results figure:

``` r
ggplot(pca$x) +
  aes(PC1,PC2) +
  geom_point(col=c("orange", "red","blue", "darkgreen"))
```

![](Class07_files/figure-commonmark/unnamed-chunk-21-1.png)

Finally, let’s plot the variable “loadings” i.e. how the original
variables contribute to the PC1.

``` r
ggplot(pca$rotation) +
  aes(PC1, rownames(pca$rotation)) +
  geom_col()
```

![](Class07_files/figure-commonmark/unnamed-chunk-22-1.png)
