# Yelena Wang (201249803)


nano: a very basic text editor pwd: print working dir ls: list files and
dirs cd: change dir rm: remove (i.e. delete) cp: copy files or dirs
`cp SOURCE DESTINATION` mv: move files or dirs `mv SOURCE DESTINATION`
(rename) less: view files (scrollable) q (quit/exit)

    KEY=~/Downloads/BGGN213_yyw.pem
    SERVER=ubuntu@ec2-44-252-53-201.us-west-2.compute.amazonaws.com

    ssh -i $KEY $SERVER
    scp -i $KEY $SERVER:/home/ubuntu/work/mm-second.x.zebrafish.txt. 

> Q1.What does the star character accomplish in `gunzip *.faa.gz`
> command here?

The \* is a wildcard. It matches any characters, so this one command
unzips every file ending in .faa.gz (all three files) at once.

> Q2. How many sequences are in this mouse.1.protein.faa file? Hint: Try
> using grep to figure this out…

57055

> Q3. What happens if you run the above head command without the \>
> mm-first.fa part?

Without \> mm-first.fa, the first 11 lines print to the screen (standard
output) and no file is created.

> Q4. What happens if you were to use two ‘\>’ symbols (i.e. \>\>
> mm-first.fa)?

`>>` appends to the end of the file instead of overwriting it. The file
would then hold the two sequences twice (4 records).

> Q5. How would you determine how many sequences are in the mm-second.fa
> file?

`grep -c ">" mm-second.fa`

95 sequences

> Q6. From reading your results into R how many alignments did we
> generate statistics for in total?

``` r
res <- read.delim("results.txt", header=FALSE)

# Set the colnames
colnames(res) <- c("qseqid", "sseqid", "pident",
                   "length", "mismatch", "gapopen",
                   "qstart", "qend", "sstart",
                   "send", "evalue", "bitscore")
nrow(res)
```

    [1] 52447

> Q7. Using the ggplot2 package make a histogram of the bitscore values.
> What do you notice here? Recall that larger bitscores are better. What
> are the 6 number summary statistics of these bitscore values?

``` r
library(ggplot2)
ggplot(res, aes(bitscore)) + geom_histogram()
```

    `stat_bin()` using `bins = 30`. Pick better value `binwidth`.

![](class15_files/figure-commonmark/unnamed-chunk-2-1.png)

``` r
summary(res$bitscore)
```

       Min. 1st Qu.  Median    Mean 3rd Qu.    Max. 
       26.2   184.0   225.0   223.3   266.0   897.0 

Most alignments sit at low bitscores (weak hits), with a long tail or
small cluster of high-scoring, strong hits.

The 6 number summary statistics of the bitscore values are: Min. 1st Qu.
Median Mean 3rd Qu. Max. 26.2 184.0 225.0 223.3 266.0 897.0

> Q8. From a new plot determine if there is a straightforward
> relationship between percent identity (pident) and bitscore (bitscore)
> for the alignments we generated (i.e. a plot of pident vs bitscore)?

``` r
ggplot(res, aes(pident, bitscore)) + geom_point(alpha = 0.1)
```

![](class15_files/figure-commonmark/unnamed-chunk-3-1.png)

There’s no straightforward relationship. Short alignments can have high
percent identity but low bitscores, because bitscore also depends on
alignment length.

> Q9. Finally, generate the following plot with associated trend line?

``` r
ggplot(res, aes(pident * length, bitscore)) +
  geom_point(alpha = 0.1) +
  geom_smooth(method = "lm", col = "red") +
  labs(x = "Percent Identity * Alignment Length", y = "Bit Score")
```

    `geom_smooth()` using formula = 'y ~ x'

![](class15_files/figure-commonmark/unnamed-chunk-4-1.png)

The plot shows a strong linear relationship between bitscore and percent
identity × length. A smaller group of points sits below the line: those
alignments have lower bitscores than the line predicts, likely because
gaps and mismatches are penalized.

> Q10. Can you generate a similar plot with -log(evalue) on the y-axis?
> Why do we typically work with -log values in this case? Note that an
> E-value of exactly 0 gives Inf here, so those points will be dropped
> from your plot.

``` r
ggplot(res, aes(pident * length, -log(evalue))) +
  geom_point(alpha = 0.1) +
  geom_smooth(method = "lm", col = "red") +
  labs(x = "Percent Identity * Alignment Length", y = "-log(E-value)")
```

    `geom_smooth()` using formula = 'y ~ x'

    Warning: Removed 284 rows containing non-finite outside the scale range
    (`stat_smooth()`).

![](class15_files/figure-commonmark/unnamed-chunk-5-1.png)

The trend is similar to the bitscore plot. -log turns E-values that span
many orders of magnitude into a readable scale where higher means
better. 284 alignments were dropped because of their E-value of 0.
