# Class06: R functions
Yelena Wang (201249803)

## Background

All functions in R have at least 3 things:

- a *name* (we pick this and use it to call the function)

- input *arguments* (one or more comma seperate inputs)

- the *body* (the lines of R code that do the work of the function)

## A first function

Let’s write a function to add some numbers:

``` r
add <- function(x,y=0,z=0){
  x+y+z
}
```

We can test it out:

``` r
add(1,100)
```

    [1] 101

``` r
add(c(1,2,10),100)
```

    [1] 101 102 110

``` r
add(100)
```

    [1] 100

Function arguments can be *required* or *optional*. This just means they
have adefault fall back value that is used if the user does not supply
one (like our`y`input above).

What if I wanted to run our `add()` function on three inputs?

``` r
add <- function(x,y=0,z=0){
  x+y+z
}
```

``` r
add(1,100,10)
```

    [1] 111

**Side note**: R has the ability to take any number of inputs that you
don’t have to spell out like or `x`, `y`, and `z` cia `...`called “dots
or”elipses” input argument.

We can explicitly output **return** a value from a funtion with the
special function `return()`. It is often a good idea to use this even
though we might not need it.

## A DNA sequence generator

Write a wee function to generate random nucleotide sequences of a user
specified length.

A useful function to get us started here is the base R `sample()`
function.

``` r
sample(x=1:10, size=1)
```

    [1] 4

Let’s make a random di-nuleotide sequence

``` r
sample(c("A","C","G","T"), size=5, replace=TRUE)
```

    [1] "G" "G" "C" "A" "A"

This is our working “snipet” of code that does what we want so lets make
it a function.

``` r
generate_dna <- function(seqlength=25){
  sample(c("A","C","G","T"), size=seqlength, replace=TRUE)
}
```

``` r
generate_dna(6)
```

    [1] "G" "G" "A" "G" "T" "C"

``` r
x <- generate_dna(6)
x
```

    [1] "A" "C" "G" "G" "G" "A"

### Optional format swith

At the minute our lovely function returns sequences like this “T” “G”
“T” “T” “G” “G” i.e. a multi elemnt haracter vector with one nuleotide
per element of the vetor.

We may want it to look like this “TFTTGG”, which will likely be more
useful.

A base R function might help us here is \`paste()

``` r
paste(c("A","G","T"),collapse="")
```

    [1] "AGT"

``` r
generate_dna <- function(seqlength=25, fasta=TRUE){
  
  n <- sample(c("A","C","G","T"), size=seqlength, replace=TRUE)
  cat("Hello...")
  
  if(fasta) {
    cat("...is it me your looking for...")
  paste(n,collapse="")
  }
  return(n)
}
```

``` r
x <- generate_dna(6, fasta=TRUE)
```

    Hello......is it me your looking for...

``` r
x
```

    [1] "C" "G" "G" "C" "G" "C"

``` r
x <- generate_dna(6, fasta=FALSE)
```

    Hello...

``` r
x
```

    [1] "G" "G" "A" "G" "T" "A"

We want FASTA format lie the rest of the world uses

> len6 AGTCAT

``` r
generate_dna <- function(seqlength=25, fasta=TRUE){
  
  n <- sample(c("A","C","G","T"), size=seqlength, replace=TRUE)

  
  if(fasta) {
    id <- paste(">len", seqlength, sep="")
    n <- paste(n,collapse="")
    
    cat(id,n, sep ="\n")
  }
  return(n)
}
```

``` r
x <- generate_dna(6)
```

    >len6
    GCGCTC

> Q.Write a function called `generate_protein()` that makes random
> peptide sequences of a user specified length in FASTA format?

``` r
aa <- c("A", "R", "N", "D", "C","Q", "E", "G", "H", "I", 
                      "L", "K", "M", "F", "P", 
                      "S", "T", "W", "Y", "V")
```

``` r
generate_protein <- function(seqlength=25){
  n <- sample(aa,size =seqlength, replace = TRUE)
  n <- paste(n, collapse="")
  
  id <- paste0(">len", seqlength)
  cat(id,n, sep="\n")
  
  return(n)
}
```

``` r
x <- generate_protein()
```

    >len25
    EKTPDIYWNNAHSTLVSHSVDFIDP

> Q. Use our new `generate_protein()` function to make a series of
> random protein sequences ranging from 6, 13 amino acids in length

``` r
x <- generate_protein(6)
```

    >len6
    GNCNSC

``` r
x <- generate_protein(7)
```

    >len7
    LDQRKTG

``` r
x <- generate_protein(8)
```

    >len8
    GLHEKLMS

``` r
x <- generate_protein(9)
```

    >len9
    DEMTCGNHH

``` r
x <- generate_protein(10)
```

    >len10
    SEKCLISNIF

``` r
x <- generate_protein(11)
```

    >len11
    GFMICRIGRPL

``` r
x <- generate_protein(12)
```

    >len12
    LDAKIQKLHYGM

``` r
x <- generate_protein(13)
```

    >len13
    WNFVFQQCWLQYW

Another very R specifi way to do this is with the `sapply()` function:

Length \| %Cov \| %Ide \| Unique \|

\|—– -\|——\|——\|——\| \| 6 \| 100 \| 100 \| No \| \| 7 \| 100 \| 100 \|
No \| \| 8 \| 89 \| 100 \| Yes \| \| 9 \| 80 \| 100 \| Yes \| \| 10 \|
82 \| 100 \| Yes \| \| 11 \| 91 \| 90 \| Yes \|

``` {sapply(6:13, generate_protein)}
```

> Q. Are these sequences unique in Nature?
