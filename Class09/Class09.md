# Class 09: Structural Bioinformatics (pt.1)
Yelena Yilin Wang (201249803)

## Background

THe [PDB database](https://www.rcsb.org) is the main repository of
biomolecular data:

We can “scrape” the PDB statistics data from
https://www.rcsb.org/statistics/summary with the **datapasta** package.

``` r
pdb <- data.frame(
  stringsAsFactors = FALSE,
       check.names = FALSE,
           Molecular.Type = c("Protein (only)",
                              "Protein/Oligosaccharide","Protein/NA",
                              "Nucleic acid (only)","Other","Oligosaccharide (only)",
                              "Total"),
              Xray = c(184948, 10729, 9345, 3222, 178, 11, 208433),
                EM = c(25926, 4048, 7539, 347, 27, 1, 37888),
               NMR = c(12907, 34, 288, 1599, 35, 6, 14869),
       Integrative = c(365L, 8L, 27L, 3L, 4L, 0L, 407L),
  Multiple.methods = c(232L, 11L, 8L, 15L, 0L, 1L, 267L),
           Neutron = c(86L, 1L, 0L, 3L, 0L, 0L, 90L),
             Other = c(32L, 0L, 0L, 1L, 0L, 4L, 37L),
             Total = c(224496, 14831, 17207, 5190, 244, 23, 261991)
       )
```

``` r
pdb
```

               Molecular.Type   Xray    EM   NMR Integrative Multiple.methods
    1          Protein (only) 184948 25926 12907         365              232
    2 Protein/Oligosaccharide  10729  4048    34           8               11
    3              Protein/NA   9345  7539   288          27                8
    4     Nucleic acid (only)   3222   347  1599           3               15
    5                   Other    178    27    35           4                0
    6  Oligosaccharide (only)     11     1     6           0                1
    7                   Total 208433 37888 14869         407              267
      Neutron Other  Total
    1      86    32 224496
    2       1     0  14831
    3       0     0  17207
    4       3     1   5190
    5       0     0    244
    6       0     4     23
    7      90    37 261991

> Q1: What percentage of structures in the PDB are solved by X-Ray and
> Electron Microscopy?

``` r
total.ind<- pdb$Molecular.Type == "Total"

n.xray <- pdb$Xray[total.ind]
n.em <- pdb$EM[total.ind]
n.total <- pdb$Total[total.ind]

round(n.xray/n.total*100,2)
```

    [1] 79.56

``` r
round(n.em/n.total*100,2)
```

    [1] 14.46

About 94.02% of structures in the PDB are solved by X-ray (79.56%) and
electron microscopy (14.46%) combined.

> Q2: What percent of structures in the PDB are protein?

``` r
n.protein <- pdb$Total[pdb$Molecular.Type == "Protein (only)"]
round(n.protein/n.total*100, 3)
```

    [1] 85.688

About 85.7% of structures in the PDB (a proportion of 0.857) are
protein-only.

> Q3: What percent of known protein sequences have a known protein
> structures?

``` r
round(224496/149430635*100,2)
```

    [1] 0.15

Only a very small rubric of 0.15% is known.

\#Mol-star viewer

> Q4: Water molecules normally have 3 atoms. Why do we see just one atom
> per water molecule in this structure?

We see only one atom per water because X-ray crystallography can’t
resolve hydrogens. Hydrogen has too few electrons to scatter X-rays
detectably, so only the oxygen position is in the structure.

An image from Mol-star of HIV-protease(or HIV-PR)

![HIV-PR is a homo-dimer with two chains](1HSG.png) \> Q5: There is a
critical “conserved” water molecule in the binding site. Can you
identify this water molecule? What residue number does this water
molecule have

The critical conserved water molecule in the binding site is residue
number 308 (HOH 308)..

> Q6: Generate and save a figure clearly showing the two distinct chains
> of HIV-protease along with the ligand. You might also consider showing
> the catalytic residues ASP 25 in each chain and the critical water (we
> recommend “Ball & Stick” for these side-chains). Add this figure to
> your Quarto document.

![The catalytic ASP25 residues and all important ative site water in
relation to the inhibitor](1HSG-ASP.png)

![Surface display showing active site cavity](1HSG-surf.png)

## Reading structural data in R

We can use the **bio3d package** to work with structural data in R:

``` r
library(bio3d)

hiv <- read.pdb("1HSG")
```

      Note: Accessing on-line PDB file

``` r
hiv
```

     Call:  read.pdb(file = "1HSG")

       Total Models#: 1
         Total Atoms#: 1686,  XYZs#: 5058  Chains#: 2  (values: A B)

         Protein Atoms#: 1514  (residues/Calpha atoms#: 198)
         Nucleic acid Atoms#: 0  (residues/phosphate atoms#: 0)

         Non-protein/nucleic Atoms#: 172  (residues: 128)
         Non-protein/nucleic resid values: [ HOH (127), MK1 (1) ]

       Protein sequence:
          PQITLWQRPLVTIKIGGQLKEALLDTGADDTVLEEMSLPGRWKPKMIGGIGGFIKVRQYD
          QILIEICGHKAIGTVLVGPTPVNIIGRNLLTQIGCTLNFPQITLWQRPLVTIKIGGQLKE
          ALLDTGADDTVLEEMSLPGRWKPKMIGGIGGFIKVRQYDQILIEICGHKAIGTVLVGPTP
          VNIIGRNLLTQIGCTLNF

    + attr: atom, xyz, seqres, helix, sheet,
            calpha, remark, call

> Q7: How many amino acid residues are there in this pdb object?

There are 198 amino acid residues in this object

> Q8: Name one of the two non-protein residues?

One of the two non-protein residues is HOH (water).

> Q9: How many protein chains are in this structure?

There are 2 protein chains in this structure (A and B).

``` r
head(hiv$atom)
```

      type eleno elety  alt resid chain resno insert      x      y     z o     b
    1 ATOM     1     N <NA>   PRO     A     1   <NA> 29.361 39.686 5.862 1 38.10
    2 ATOM     2    CA <NA>   PRO     A     1   <NA> 30.307 38.663 5.319 1 40.62
    3 ATOM     3     C <NA>   PRO     A     1   <NA> 29.760 38.071 4.022 1 42.64
    4 ATOM     4     O <NA>   PRO     A     1   <NA> 28.600 38.302 3.676 1 43.40
    5 ATOM     5    CB <NA>   PRO     A     1   <NA> 30.508 37.541 6.342 1 37.87
    6 ATOM     6    CG <NA>   PRO     A     1   <NA> 29.296 37.591 7.162 1 38.40
      segid elesy charge
    1  <NA>     N   <NA>
    2  <NA>     C   <NA>
    3  <NA>     C   <NA>
    4  <NA>     O   <NA>
    5  <NA>     C   <NA>
    6  <NA>     C   <NA>

``` r
pdbseq(hiv)
```

      1   2   3   4   5   6   7   8   9  10  11  12  13  14  15  16  17  18  19  20 
    "P" "Q" "I" "T" "L" "W" "Q" "R" "P" "L" "V" "T" "I" "K" "I" "G" "G" "Q" "L" "K" 
     21  22  23  24  25  26  27  28  29  30  31  32  33  34  35  36  37  38  39  40 
    "E" "A" "L" "L" "D" "T" "G" "A" "D" "D" "T" "V" "L" "E" "E" "M" "S" "L" "P" "G" 
     41  42  43  44  45  46  47  48  49  50  51  52  53  54  55  56  57  58  59  60 
    "R" "W" "K" "P" "K" "M" "I" "G" "G" "I" "G" "G" "F" "I" "K" "V" "R" "Q" "Y" "D" 
     61  62  63  64  65  66  67  68  69  70  71  72  73  74  75  76  77  78  79  80 
    "Q" "I" "L" "I" "E" "I" "C" "G" "H" "K" "A" "I" "G" "T" "V" "L" "V" "G" "P" "T" 
     81  82  83  84  85  86  87  88  89  90  91  92  93  94  95  96  97  98  99   1 
    "P" "V" "N" "I" "I" "G" "R" "N" "L" "L" "T" "Q" "I" "G" "C" "T" "L" "N" "F" "P" 
      2   3   4   5   6   7   8   9  10  11  12  13  14  15  16  17  18  19  20  21 
    "Q" "I" "T" "L" "W" "Q" "R" "P" "L" "V" "T" "I" "K" "I" "G" "G" "Q" "L" "K" "E" 
     22  23  24  25  26  27  28  29  30  31  32  33  34  35  36  37  38  39  40  41 
    "A" "L" "L" "D" "T" "G" "A" "D" "D" "T" "V" "L" "E" "E" "M" "S" "L" "P" "G" "R" 
     42  43  44  45  46  47  48  49  50  51  52  53  54  55  56  57  58  59  60  61 
    "W" "K" "P" "K" "M" "I" "G" "G" "I" "G" "G" "F" "I" "K" "V" "R" "Q" "Y" "D" "Q" 
     62  63  64  65  66  67  68  69  70  71  72  73  74  75  76  77  78  79  80  81 
    "I" "L" "I" "E" "I" "C" "G" "H" "K" "A" "I" "G" "T" "V" "L" "V" "G" "P" "T" "P" 
     82  83  84  85  86  87  88  89  90  91  92  93  94  95  96  97  98  99 
    "V" "N" "I" "I" "G" "R" "N" "L" "L" "T" "Q" "I" "G" "C" "T" "L" "N" "F" 

``` r
library(bio3dview)

#view.pdb(hiv)
```

``` r
asp <- atom.select(hiv, resno=25)

view.pdb(hiv,
         highlight = asp, 
         highlight.style = "spacefill")
```

``` r
asp <- atom.select(hiv, resno=25)

view.pdb(hiv,
         highlight = asp, 
         highlight.style = "spacefill",
         backgroundColor = "pink")
```

## Predict protein dynamics

let’s predict the internal dynamics and flexibility of ADK:

``` r
adk <- read.pdb("6s36")
```

      Note: Accessing on-line PDB file
       PDB has ALT records, taking A only, rm.alt=TRUE

``` r
m <- nma(adk)
```

     Building Hessian...        Done in 0.009 seconds.
     Diagonalizing Hessian...   Done in 0.195 seconds.

``` r
plot(m)
```

![](Class09_files/figure-commonmark/unnamed-chunk-13-1.png)

``` r
mktrj(m, file = "adk_dynamics.pdb")
```

``` r
#view.nma(m)
```
