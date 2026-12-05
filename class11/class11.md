# Class 11: Protein Structure Prediction with AlphaFold
Josephine Alexandra (200322329)

- [1. Overview](#1-overview)
- [2. Custom Analysis of Resulting
  Models](#2-custom-analysis-of-resulting-models)
  - [Predicted Alignment Error for
    Domains](#predicted-alignment-error-for-domains)
  - [Residue Conservation from Alignment
    File](#residue-conservation-from-alignment-file)

# 1. Overview

> In this lab, we will use AlphaFold to predict protein structure from
> sequence.

# 2. Custom Analysis of Resulting Models

``` r
results_dir <- "hivprdimer_23119/" 
```

``` r
# File names for all PDB models
pdb_files <- list.files(path=results_dir,
                        pattern="*.pdb",
                        full.names = TRUE)

# Print our PDB file names
basename(pdb_files)
```

    [1] "hivprdimer_23119_unrelaxed_rank_001_alphafold2_multimer_v3_model_4_seed_000.pdb"
    [2] "hivprdimer_23119_unrelaxed_rank_002_alphafold2_multimer_v3_model_1_seed_000.pdb"
    [3] "hivprdimer_23119_unrelaxed_rank_003_alphafold2_multimer_v3_model_5_seed_000.pdb"
    [4] "hivprdimer_23119_unrelaxed_rank_004_alphafold2_multimer_v3_model_2_seed_000.pdb"
    [5] "hivprdimer_23119_unrelaxed_rank_005_alphafold2_multimer_v3_model_3_seed_000.pdb"

``` r
library(bio3d)

# Read all data from Models 
#  and superpose/fit coords
pdbs <- pdbaln(pdb_files, fit=TRUE, exefile="msa")
```

    Reading PDB files:
    hivprdimer_23119//hivprdimer_23119_unrelaxed_rank_001_alphafold2_multimer_v3_model_4_seed_000.pdb
    hivprdimer_23119//hivprdimer_23119_unrelaxed_rank_002_alphafold2_multimer_v3_model_1_seed_000.pdb
    hivprdimer_23119//hivprdimer_23119_unrelaxed_rank_003_alphafold2_multimer_v3_model_5_seed_000.pdb
    hivprdimer_23119//hivprdimer_23119_unrelaxed_rank_004_alphafold2_multimer_v3_model_2_seed_000.pdb
    hivprdimer_23119//hivprdimer_23119_unrelaxed_rank_005_alphafold2_multimer_v3_model_3_seed_000.pdb
    .....

    Extracting sequences

    pdb/seq: 1   name: hivprdimer_23119//hivprdimer_23119_unrelaxed_rank_001_alphafold2_multimer_v3_model_4_seed_000.pdb 
    pdb/seq: 2   name: hivprdimer_23119//hivprdimer_23119_unrelaxed_rank_002_alphafold2_multimer_v3_model_1_seed_000.pdb 
    pdb/seq: 3   name: hivprdimer_23119//hivprdimer_23119_unrelaxed_rank_003_alphafold2_multimer_v3_model_5_seed_000.pdb 
    pdb/seq: 4   name: hivprdimer_23119//hivprdimer_23119_unrelaxed_rank_004_alphafold2_multimer_v3_model_2_seed_000.pdb 
    pdb/seq: 5   name: hivprdimer_23119//hivprdimer_23119_unrelaxed_rank_005_alphafold2_multimer_v3_model_3_seed_000.pdb 

``` r
pdbs
```

                                   1        .         .         .         .         50 
    [Truncated_Name:1]hivprdimer   PQITLWQRPLVTIKIGGQLKEALLDTGADDTVLEEMSLPGRWKPKMIGGI
    [Truncated_Name:2]hivprdimer   PQITLWQRPLVTIKIGGQLKEALLDTGADDTVLEEMSLPGRWKPKMIGGI
    [Truncated_Name:3]hivprdimer   PQITLWQRPLVTIKIGGQLKEALLDTGADDTVLEEMSLPGRWKPKMIGGI
    [Truncated_Name:4]hivprdimer   PQITLWQRPLVTIKIGGQLKEALLDTGADDTVLEEMSLPGRWKPKMIGGI
    [Truncated_Name:5]hivprdimer   PQITLWQRPLVTIKIGGQLKEALLDTGADDTVLEEMSLPGRWKPKMIGGI
                                   ************************************************** 
                                   1        .         .         .         .         50 

                                  51        .         .         .         .         100 
    [Truncated_Name:1]hivprdimer   GGFIKVRQYDQILIEICGHKAIGTVLVGPTPVNIIGRNLLTQIGCTLNFP
    [Truncated_Name:2]hivprdimer   GGFIKVRQYDQILIEICGHKAIGTVLVGPTPVNIIGRNLLTQIGCTLNFP
    [Truncated_Name:3]hivprdimer   GGFIKVRQYDQILIEICGHKAIGTVLVGPTPVNIIGRNLLTQIGCTLNFP
    [Truncated_Name:4]hivprdimer   GGFIKVRQYDQILIEICGHKAIGTVLVGPTPVNIIGRNLLTQIGCTLNFP
    [Truncated_Name:5]hivprdimer   GGFIKVRQYDQILIEICGHKAIGTVLVGPTPVNIIGRNLLTQIGCTLNFP
                                   ************************************************** 
                                  51        .         .         .         .         100 

                                 101        .         .         .         .         150 
    [Truncated_Name:1]hivprdimer   QITLWQRPLVTIKIGGQLKEALLDTGADDTVLEEMSLPGRWKPKMIGGIG
    [Truncated_Name:2]hivprdimer   QITLWQRPLVTIKIGGQLKEALLDTGADDTVLEEMSLPGRWKPKMIGGIG
    [Truncated_Name:3]hivprdimer   QITLWQRPLVTIKIGGQLKEALLDTGADDTVLEEMSLPGRWKPKMIGGIG
    [Truncated_Name:4]hivprdimer   QITLWQRPLVTIKIGGQLKEALLDTGADDTVLEEMSLPGRWKPKMIGGIG
    [Truncated_Name:5]hivprdimer   QITLWQRPLVTIKIGGQLKEALLDTGADDTVLEEMSLPGRWKPKMIGGIG
                                   ************************************************** 
                                 101        .         .         .         .         150 

                                 151        .         .         .         .       198 
    [Truncated_Name:1]hivprdimer   GFIKVRQYDQILIEICGHKAIGTVLVGPTPVNIIGRNLLTQIGCTLNF
    [Truncated_Name:2]hivprdimer   GFIKVRQYDQILIEICGHKAIGTVLVGPTPVNIIGRNLLTQIGCTLNF
    [Truncated_Name:3]hivprdimer   GFIKVRQYDQILIEICGHKAIGTVLVGPTPVNIIGRNLLTQIGCTLNF
    [Truncated_Name:4]hivprdimer   GFIKVRQYDQILIEICGHKAIGTVLVGPTPVNIIGRNLLTQIGCTLNF
    [Truncated_Name:5]hivprdimer   GFIKVRQYDQILIEICGHKAIGTVLVGPTPVNIIGRNLLTQIGCTLNF
                                   ************************************************ 
                                 151        .         .         .         .       198 

    Call:
      pdbaln(files = pdb_files, fit = TRUE, exefile = "msa")

    Class:
      pdbs, fasta

    Alignment dimensions:
      5 sequence rows; 198 position columns (198 non-gap, 0 gap) 

    + attr: xyz, resno, b, chain, id, ali, resid, sse, call

> RMSD is a standard measure of structural distance between coordinate
> sets. We can use the rmsd() function to calculate the RMSD between all
> pairs models.

``` r
rd <- rmsd(pdbs, fit=T)
```

    Warning in rmsd(pdbs, fit = T): No indices provided, using the 198 non NA positions

``` r
range(rd)
```

    [1]  0.000 13.518

> Draw a heatmap of these RMSD matrix values.

``` r
library(pheatmap)

colnames(rd) <- paste0("m",1:5)
rownames(rd) <- paste0("m",1:5)
pheatmap(rd)
```

![](class11_files/figure-commonmark/unnamed-chunk-7-1.png)

> Now lets plot the pLDDT values across all models. Recall that this
> information is in the B-factor column of each model and that this is
> stored in our aligned pdbs object as pdbs\$b with a row per
> structure/model.

``` r
# Read a reference PDB structure
pdb <- read.pdb("1hsg")
```

      Note: Accessing on-line PDB file

> You could optionally obtain secondary structure from a call to
> stride() or dssp() on any of the model structures.

``` r
plotb3(pdbs$b[1,], typ="l", lwd=2, sse=pdb)
points(pdbs$b[2,], typ="l", col="red")
points(pdbs$b[3,], typ="l", col="blue")
points(pdbs$b[4,], typ="l", col="darkgreen")
points(pdbs$b[5,], typ="l", col="orange")
abline(v=100, col="gray")
```

![](class11_files/figure-commonmark/unnamed-chunk-9-1.png)

> We can improve the superposition/fitting of our models by finding the
> most consistent “rigid core” common across all the models. For this we
> will use the core.find() function:

``` r
core <- core.find(pdbs)
```

     core size 197 of 198  vol = 8028.27 
     core size 196 of 198  vol = 7827.093 
     core size 195 of 198  vol = 7461.766 
     core size 194 of 198  vol = 6456.801 
     core size 193 of 198  vol = 4705.981 
     core size 192 of 198  vol = 3909.438 
     core size 191 of 198  vol = 3630.838 
     core size 190 of 198  vol = 3450.473 
     core size 189 of 198  vol = 3280.428 
     core size 188 of 198  vol = 3155.17 
     core size 187 of 198  vol = 3012.719 
     core size 186 of 198  vol = 2878.529 
     core size 185 of 198  vol = 2776.388 
     core size 184 of 198  vol = 2683.469 
     core size 183 of 198  vol = 2573.218 
     core size 182 of 198  vol = 2501.259 
     core size 181 of 198  vol = 2414.041 
     core size 180 of 198  vol = 2350.316 
     core size 179 of 198  vol = 2272.869 
     core size 178 of 198  vol = 2177.022 
     core size 177 of 198  vol = 2092.528 
     core size 176 of 198  vol = 2021.54 
     core size 175 of 198  vol = 1955.384 
     core size 174 of 198  vol = 1904.335 
     core size 173 of 198  vol = 1836.902 
     core size 172 of 198  vol = 1776.998 
     core size 171 of 198  vol = 1714.532 
     core size 170 of 198  vol = 1670.952 
     core size 169 of 198  vol = 1607.688 
     core size 168 of 198  vol = 1556.992 
     core size 167 of 198  vol = 1478.574 
     core size 166 of 198  vol = 1432.933 
     core size 165 of 198  vol = 1375.191 
     core size 164 of 198  vol = 1334.825 
     core size 163 of 198  vol = 1253.844 
     core size 162 of 198  vol = 1210.026 
     core size 161 of 198  vol = 1155.376 
     core size 160 of 198  vol = 1114.032 
     core size 159 of 198  vol = 1073.898 
     core size 158 of 198  vol = 1036.767 
     core size 157 of 198  vol = 997.326 
     core size 156 of 198  vol = 960.505 
     core size 155 of 198  vol = 907.444 
     core size 154 of 198  vol = 855.915 
     core size 153 of 198  vol = 798.195 
     core size 152 of 198  vol = 748.964 
     core size 151 of 198  vol = 718.816 
     core size 150 of 198  vol = 687.033 
     core size 149 of 198  vol = 660.144 
     core size 148 of 198  vol = 632.007 
     core size 147 of 198  vol = 606.828 
     core size 146 of 198  vol = 582.664 
     core size 145 of 198  vol = 560.247 
     core size 144 of 198  vol = 537.765 
     core size 143 of 198  vol = 510.46 
     core size 142 of 198  vol = 488.155 
     core size 141 of 198  vol = 457.444 
     core size 140 of 198  vol = 428.113 
     core size 139 of 198  vol = 398.47 
     core size 138 of 198  vol = 371.748 
     core size 137 of 198  vol = 352.536 
     core size 136 of 198  vol = 335.844 
     core size 135 of 198  vol = 314.938 
     core size 134 of 198  vol = 295.553 
     core size 133 of 198  vol = 278.546 
     core size 132 of 198  vol = 265.393 
     core size 131 of 198  vol = 247.085 
     core size 130 of 198  vol = 232.645 
     core size 129 of 198  vol = 223.676 
     core size 128 of 198  vol = 215.081 
     core size 127 of 198  vol = 199.801 
     core size 126 of 198  vol = 189.23 
     core size 125 of 198  vol = 176.512 
     core size 124 of 198  vol = 164.235 
     core size 123 of 198  vol = 156.227 
     core size 122 of 198  vol = 141.708 
     core size 121 of 198  vol = 129.616 
     core size 120 of 198  vol = 121.05 
     core size 119 of 198  vol = 112.446 
     core size 118 of 198  vol = 104.055 
     core size 117 of 198  vol = 98.42 
     core size 116 of 198  vol = 89.248 
     core size 115 of 198  vol = 81.114 
     core size 114 of 198  vol = 76.484 
     core size 113 of 198  vol = 70.814 
     core size 112 of 198  vol = 64.573 
     core size 111 of 198  vol = 58.05 
     core size 110 of 198  vol = 53.388 
     core size 109 of 198  vol = 49.69 
     core size 108 of 198  vol = 43.832 
     core size 107 of 198  vol = 37.62 
     core size 106 of 198  vol = 33.716 
     core size 105 of 198  vol = 29.127 
     core size 104 of 198  vol = 26.958 
     core size 103 of 198  vol = 24.82 
     core size 102 of 198  vol = 21.3 
     core size 101 of 198  vol = 17.628 
     core size 100 of 198  vol = 15.168 
     core size 99 of 198  vol = 13.211 
     core size 98 of 198  vol = 11.687 
     core size 97 of 198  vol = 9.959 
     core size 96 of 198  vol = 8.046 
     core size 95 of 198  vol = 7.106 
     core size 94 of 198  vol = 5.264 
     core size 93 of 198  vol = 4.292 
     core size 92 of 198  vol = 3.443 
     core size 91 of 198  vol = 2.457 
     core size 90 of 198  vol = 1.846 
     core size 89 of 198  vol = 1.47 
     core size 88 of 198  vol = 1.19 
     core size 87 of 198  vol = 0.976 
     core size 86 of 198  vol = 0.759 
     core size 85 of 198  vol = 0.584 
     core size 84 of 198  vol = 0.51 
     core size 83 of 198  vol = 0.416 
     FINISHED: Min vol ( 0.5 ) reached

> We can now use the identified core atom positions as a basis for a
> more suitable superposition and write out the fitted structures to a
> directory called corefit_structures:

``` r
core.inds <- print(core, vol=0.5)
```

    # 84 positions (cumulative volume <= 0.5 Angstrom^3) 
      start end length
    1     9  48     40
    2    52  95     44

``` r
xyz <- pdbfit(pdbs, core.inds, outpath="corefit_structures")
```

> The resulting superposed coordinates are written to a new director
> called corefit_structures/. We can now open these in Mol\* and color
> by the Atom Property of Uncertainty/Disorder (i.e. the B-factor column
> that contains the pLDDT scores Figure 19):

> Now we can examine the RMSF between positions of the structure. RMSF
> is an often used measure of conformational variance along the
> structure:

``` r
rf <- rmsf(xyz)

plotb3(rf, sse=pdb)
abline(v=100, col="gray", ylab="RMSF")
```

![](class11_files/figure-commonmark/unnamed-chunk-13-1.png)

## Predicted Alignment Error for Domains

> Independent of the 3D structure, AlphaFold produces an output called
> Predicted Aligned Error (PAE). This is detailed in the JSON format
> result files, one for each model structure.

> Below we read these files and see that AlphaFold produces a useful
> inter-domain prediction for model 1 (and 2) but not for model 5 (or
> indeed models 3, 4, and 5):

``` r
library(jsonlite)

# Listing of all PAE JSON files
pae_files <- list.files(path=results_dir,
                        pattern=".*model.*\\.json",
                        full.names = TRUE)
```

> For example purposes lets read the 1st and 5th files (you can read the
> others and make similar plots).

``` r
pae1 <- read_json(pae_files[1],simplifyVector = TRUE)
pae5 <- read_json(pae_files[5],simplifyVector = TRUE)

attributes(pae1)
```

    $names
    [1] "plddt"   "max_pae" "pae"     "ptm"     "iptm"    "ipsae"   "pdockq" 
    [8] "pdockq2"

``` r
# Per-residue pLDDT scores 
#  same as B-factor of PDB..
head(pae1$plddt) 
```

    [1] 90.69 93.12 93.62 92.88 95.25 89.56

> The maximum PAE values are useful for ranking models. Here we can see
> that model 5 is much worse than model 1. The lower the PAE score the
> better. How about the other models, what are thir max PAE scores?

``` r
pae1$max_pae
```

    [1] 12.90625

``` r
pae5$max_pae
```

    [1] 30.07812

> We can plot the N by N (where N is the number of residues) PAE scores
> with ggplot or with functions from the Bio3D package:

``` r
plot.dmat(pae1$pae, 
          xlab="Residue Position (i)",
          ylab="Residue Position (j)")
```

![](class11_files/figure-commonmark/unnamed-chunk-19-1.png)

``` r
plot.dmat(pae5$pae, 
          xlab="Residue Position (i)",
          ylab="Residue Position (j)",
          grid.col = "black",
          zlim=c(0,30))
```

![](class11_files/figure-commonmark/unnamed-chunk-20-1.png)

> We should really plot all of these using the same z range. Here is the
> model 1 plot again but this time using the same data range as the plot
> for model 5:

``` r
plot.dmat(pae1$pae, 
          xlab="Residue Position (i)",
          ylab="Residue Position (j)",
          grid.col = "black",
          zlim=c(0,30))
```

![](class11_files/figure-commonmark/unnamed-chunk-21-1.png)

## Residue Conservation from Alignment File

``` r
aln_file <- list.files(path=results_dir,
                       pattern=".a3m$",
                        full.names = TRUE)
aln_file
```

    [1] "hivprdimer_23119//hivprdimer_23119.a3m"

``` r
aln <- read.fasta(aln_file[1], to.upper = TRUE)
```

    [1] " ** Duplicated sequence id's: 101 **"
    [2] " ** Duplicated sequence id's: 101 **"

> How many sequences are in this alignment

``` r
dim(aln$ali)
```

    [1] 5397  132

> We can score residue conservation in the alignment with the conserv()
> function.

``` r
sim <- conserv(aln)
```

``` r
plotb3(sim[1:99], sse=trim.pdb(pdb, chain="A"),
       ylab="Conservation Score")
```

![](class11_files/figure-commonmark/unnamed-chunk-26-1.png)

> Note the conserved Active Site residues D25, T26, G27, A28. These
> positions will stand out if we generate a consensus sequence with a
> high cutoff value:

``` r
con <- consensus(aln, cutoff = 0.9)
con$seq
```

      [1] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
     [19] "-" "-" "-" "-" "-" "-" "D" "T" "G" "A" "-" "-" "-" "-" "-" "-" "-" "-"
     [37] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
     [55] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
     [73] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
     [91] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
    [109] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
    [127] "-" "-" "-" "-" "-" "-"

> For a final visualization of these functionally important sites we can
> map this conservation score to the Occupancy column of a PDB file for
> viewing in molecular viewer programs such as Mol\*, PyMol, VMD,
> chimera etc.

``` r
m1.pdb <- read.pdb(pdb_files[1])
occ <- vec2resno(c(sim[1:99], sim[1:99]), m1.pdb$atom$resno)
write.pdb(m1.pdb, o=occ, file="m1_conserv.pdb")
```
