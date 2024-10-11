You can try `piawka` with the (part of) genomic variant data we made for Siberian *Arabidopsis lyrata* populations. `alyrata_scaff_1_10000k-10500k.vcf.gz` contains data for diploids and polyploids with various amounts of missing data split into several admixture groups defined in `groups.tsv` file. There are ~0.5M sites and 4 groups.

The following lazy time tests were run on a MacBook Pro M1. Software versions: `gawk==5.3.1, tabix==1.21, piawka==0.8.5`.

### Single-threaded execution

In the most simple case, one would calculate summary pi and Dxy for each group and combination of groups for the entire region covered by the VCF file as follows.

> (`stderr` stream was removed, time was measured with `time`, and tab-separated output was aligned using `column -t`.)

```console
cd piawka/examples
piawka -v alyrata_scaff_1_10000k-10500k.vcf.gz -g groups.tsv 

locus                                 nSites  pop1              pop2          nUsed   metric  value
alyrata_scaff_1_10000k-10500k.vcf.gz  500059  PUWS_4n           .             227769  pi      0.00893565
alyrata_scaff_1_10000k-10500k.vcf.gz  500059  LE_2n             .             229579  pi      0.00746886
alyrata_scaff_1_10000k-10500k.vcf.gz  500059  UKScandinavia_2n  .             216230  pi      0.00844215
alyrata_scaff_1_10000k-10500k.vcf.gz  500059  CESiberia_2n      .             227336  pi      0.00749526
alyrata_scaff_1_10000k-10500k.vcf.gz  500059  PUWS_4n           LE_2n         223153  Dxy     0.00930029
alyrata_scaff_1_10000k-10500k.vcf.gz  500059  UKScandinavia_2n  LE_2n         210639  Dxy     0.0125253
alyrata_scaff_1_10000k-10500k.vcf.gz  500059  PUWS_4n           CESiberia_2n  221210  Dxy     0.00954623
alyrata_scaff_1_10000k-10500k.vcf.gz  500059  LE_2n             CESiberia_2n  222813  Dxy     0.00882309
alyrata_scaff_1_10000k-10500k.vcf.gz  500059  UKScandinavia_2n  CESiberia_2n  210203  Dxy     0.0127778
alyrata_scaff_1_10000k-10500k.vcf.gz  500059  UKScandinavia_2n  PUWS_4n       210950  Dxy     0.0124935

# took 15.7s
```

### Parallel execution

```console
piawka -v alyrata_scaff_1_10000k-10500k.vcf.gz -g groups.tsv -j 5

locus                                 nSites  pop1              pop2          nUsed   metric  value       numerator  denominator  nGeno     nMiss
alyrata_scaff_1_10000k-10500k.vcf.gz  518807  LE_2n             CESiberia_2n  222813  Dxy     0.00882309  913630     103549844    10109178  1333884
alyrata_scaff_1_10000k-10500k.vcf.gz  518807  UKScandinavia_2n  CESiberia_2n  210203  Dxy     0.0127778   380878     29807820     5255248   544428
alyrata_scaff_1_10000k-10500k.vcf.gz  518807  PUWS_4n           LE_2n         223153  Dxy     0.00930029  1694382    182185992    12578428  1604790
alyrata_scaff_1_10000k-10500k.vcf.gz  518807  LE_2n             .             229579  pi      0.00746886  1601780    214460984    6855312   950374
alyrata_scaff_1_10000k-10500k.vcf.gz  518807  UKScandinavia_2n  .             216230  pi      0.00844215  146596     17364766     2001382   160918
alyrata_scaff_1_10000k-10500k.vcf.gz  518807  PUWS_4n           .             227769  pi      0.00893565  1315048    147168740    5723116   654416
alyrata_scaff_1_10000k-10500k.vcf.gz  518807  UKScandinavia_2n  PUWS_4n       210950  Dxy     0.0124935   656224     52525176     7724498   815334
alyrata_scaff_1_10000k-10500k.vcf.gz  518807  UKScandinavia_2n  LE_2n         210639  Dxy     0.0125253   791816     63217492     8856694   1111292
alyrata_scaff_1_10000k-10500k.vcf.gz  518807  CESiberia_2n      .             227336  pi      0.00749526  348202     46456290     3253866   383510
alyrata_scaff_1_10000k-10500k.vcf.gz  518807  PUWS_4n           CESiberia_2n  221210  Dxy     0.00954623  818512     85741872     8976982   1037926

# took 4.6s
```

Several things to note:
 - more threads does not always mean faster execution due to IO bottleneck
 - the `nSites` values in the output can be different: in the single-threaded version it can be inferred from the `POS` field of the VCF file, whereas multithreaded version has to count lines
 - the order of the output lines may be different
 - the output always has `--all` columns because they are used internally by `summarize_blks.awk`

> Pro tip: multithreaded execution without `--bed` and/or `--targets` is limited in speed due to the need to traverse the entire file end to end. For best performance with large files, first make a BED file with windows covering the VCF file (e.g. with `bedtools makewindows`), add the 4th column containing the same value in all windows, then use it as the `--bed` argument and pipe `piawka` output to `summarize_blks.awk`.

### Calculation over multiple regions

A common usecase is running `piawka` for a set of genomic regions (genes or windows). Having a BED file with these regions (like example `genes.bed`) at hand, this can be done like:

```console
piawka -v alyrata_scaff_1_10000k-10500k.vcf.gz -g groups.tsv -b genes.bed -j 5

locus      nSites  pop1              pop2          nUsed  metric  value
AL5G20950  183     PUWS_4n           .             96     pi      0.00366512
AL5G20950  183     LE_2n             .             96     pi      0.0112503
AL5G20950  183     UKScandinavia_2n  .             96     pi      0.00589623
AL5G20950  183     CESiberia_2n      .             95     pi      0.00764818
AL5G20950  183     PUWS_4n           LE_2n         96     Dxy     0.00924206
AL5G20950  183     UKScandinavia_2n  LE_2n         96     Dxy     0.0104332
AL5G20950  183     PUWS_4n           CESiberia_2n  95     Dxy     0.00548654
AL5G20950  183     LE_2n             CESiberia_2n  95     Dxy     0.0104044
AL5G20950  183     UKScandinavia_2n  CESiberia_2n  95     Dxy     0.00502513
AL5G20950  183     UKScandinavia_2n  PUWS_4n       96     Dxy     0.00531701
# . . . output for other genes follows

# took 2.9s
```

### Special case: numerous very short BED entries (e.g. single sites)

Sometimes it is necessary to analyze a subset of positions from a region (e.g. fourfold or zerofold sites in every gene). Going the normal `-b` way can take too much time due to an enormous number of `tabix` queries to be run. For this case, we have added the `-B` option that makes use of the `tabix -T` option. It aggregates adjacent small BED entries into bigger regions that are queried for, and the smaller regions are then retrieved using scanning rather than indexing.

Example below was made with [`degenotate`](https://github.com/harvardinformatics/degenotate). At preparation step, `degeneracy-all-sites.bed` is made using `degenotate` with annotation file and reference genome sequence. Then following steps are needed to extract 0-folds and 4-folds and calculate genewise $π$ and $D_{xy}$ from them:

```console
cd piawka/examples/degenotate

# Extract 0fold and 4fold BED lines, remove position info attached to gene name by degenotate
awk -v OFS="\t" '$5==0 { sub(/:[0-9]+$/, "", $4); print $0 }' degeneracy-all-sites.bed > zerofolds.bed
awk -v OFS="\t" '$5==4 { sub(/:[0-9]+$/, "", $4); print $0 }' degeneracy-all-sites.bed > fourfolds.bed

piawka -v ../alyrata_scaff_1_10000k-10500k.vcf.gz -g ../groups.tsv -B zerofolds.bed -j 5
piawka -v ../alyrata_scaff_1_10000k-10500k.vcf.gz —g ../groups.tsv -B fourfolds.bed -j 5

# very long output; last stage takes 1.7s for zerofolds.bed
```

> To generate output for every single site separately, add the `--persite` argument.

Note that in addition to the `--targets` file it is also possible to add the `-b` BED file to guide `piawka` how to aggregate the regions, which might result in a speedup.