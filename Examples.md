You can try `piawka` with the (part of) genomic variant data we made for Siberian *Arabidopsis lyrata* populations. `alyrata_scaff_1_10000k-10500k.vcf.gz` contains data for diploids and polyploids with various amounts of missing data split into several admixture groups defined in `groups.tsv` file. There are ~0.5M sites and 4 groups.

The following lazy time tests were run on a Lenovo laptop with a 12th gen Core i7 and an SSD (it matters because `piawka` performance is often IO-bound). Software versions: `gawk==5.3.1, tabix==1.21, piawka==0.8.1`.

### Single-threaded execution

In the most simple case, one would calculate summary pi and Dxy for each group and combination of groups for the entire region covered by the VCF file as follows.

> (`stderr` stream was removed, time was measured with `time`, and tab-separated output was aligned using `column -t`.)

```console
cd piawka/examples
piawka -v alyrata_scaff_1_10000k-10500k.vcf.gz -g groups.tsv 

  locus                                   nSites  pop1                    pop2            nUsed   metric  value
  alyrata_scaff_1_10000k-10500k.vcf.gz    500059  PUWS_4n                 .               227769  pi      0.00893565
  alyrata_scaff_1_10000k-10500k.vcf.gz    500059  LE_2n                   .               229579  pi      0.00746886
  alyrata_scaff_1_10000k-10500k.vcf.gz    500059  UKScandinavia_2n        .               216230  pi      0.00844215
  alyrata_scaff_1_10000k-10500k.vcf.gz    500059  CESiberia_2n            .               227336  pi      0.00749526
  alyrata_scaff_1_10000k-10500k.vcf.gz    500059  PUWS_4n                 LE_2n           223099  Dxy     0.0092866
  alyrata_scaff_1_10000k-10500k.vcf.gz    500059  UKScandinavia_2n        LE_2n           210479  Dxy     0.0120852
  alyrata_scaff_1_10000k-10500k.vcf.gz    500059  PUWS_4n                 CESiberia_2n    221167  Dxy     0.00953082
  alyrata_scaff_1_10000k-10500k.vcf.gz    500059  LE_2n                   CESiberia_2n    222783  Dxy     0.00880589
  alyrata_scaff_1_10000k-10500k.vcf.gz    500059  UKScandinavia_2n        CESiberia_2n    210044  Dxy     0.0123372
  alyrata_scaff_1_10000k-10500k.vcf.gz    500059  UKScandinavia_2n        PUWS_4n         210756  Dxy     0.0119923

# took 18.7s
```

### Parallel execution

```console
piawka -v alyrata_scaff_1_10000k-10500k.vcf.gz -g groups.tsv -j 5

  locus                                 nSites  pop1              pop2          nUsed   metric  value       numerator  denominator  nGeno     nMiss
  alyrata_scaff_1_10000k-10500k.vcf.gz  518807  LE_2n             CESiberia_2n  222780  Dxy     0.00879969  911180     103546876    10109178  1333884
  alyrata_scaff_1_10000k-10500k.vcf.gz  518807  UKScandinavia_2n  CESiberia_2n  210048  Dxy     0.0123527   368006     29791656     5255248   544428
  alyrata_scaff_1_10000k-10500k.vcf.gz  518807  PUWS_4n           LE_2n         223098  Dxy     0.00928331  1691078    182163256    12578428  1604790
  alyrata_scaff_1_10000k-10500k.vcf.gz  518807  LE_2n             .             229579  pi      0.00746886  1601780    214460984    6855312   950374
  alyrata_scaff_1_10000k-10500k.vcf.gz  518807  UKScandinavia_2n  .             216230  pi      0.00844215  146596     17364766     2001382   160918
  alyrata_scaff_1_10000k-10500k.vcf.gz  518807  PUWS_4n           .             227769  pi      0.00893565  1315048    147168740    5723116   654416
  alyrata_scaff_1_10000k-10500k.vcf.gz  518807  UKScandinavia_2n  PUWS_4n       210759  Dxy     0.0120029   630076     52493496     7724498   815334
  alyrata_scaff_1_10000k-10500k.vcf.gz  518807  UKScandinavia_2n  LE_2n         210479  Dxy     0.0120962   764282     63183676     8856694   1111292
  alyrata_scaff_1_10000k-10500k.vcf.gz  518807  CESiberia_2n      .             227336  pi      0.00749526  348202     46456290     3253866   383510
  alyrata_scaff_1_10000k-10500k.vcf.gz  518807  PUWS_4n           CESiberia_2n  221165  Dxy     0.00952823  816860     85730488     8976982   1037926

# took 5.7s
```

Several things to note:
 - more threads does not always mean faster execution due to IO bottleneck
 - the `nSites` values in the output can be different from the single-threaded execution because in the single-threaded version it can be inferred from the `POS` field of the VCF file, whereas multithreaded version can only count lines
 - the order of the output lines may be different

### Calculation over multiple regions

A common usecase is running `piawka` for a set of genomic regions (genes or windows). Having a BED file with these regions (like example `genes.bed`) at hand, this can be done like:

```console
piawka -v alyrata_scaff_1_10000k-10500k.vcf.gz -g groups.tsv -b genes.bed -j 5

  locus      nSites  pop1              pop2          nUsed  metric  value
# . . . long output for each gene
  AL1G37410  1687    PUWS_4n           .             710    pi      0.00797565
  AL1G37410  1687    LE_2n             .             711    pi      0.010842
  AL1G37410  1687    UKScandinavia_2n  .             711    pi      0.0128193
  AL1G37410  1687    CESiberia_2n      .             711    pi      0.0104825
  AL1G37410  1687    PUWS_4n           LE_2n         710    Dxy     0.00999878
  AL1G37410  1687    UKScandinavia_2n  LE_2n         711    Dxy     0.0152978
  AL1G37410  1687    PUWS_4n           CESiberia_2n  710    Dxy     0.00947827
  AL1G37410  1687    LE_2n             CESiberia_2n  711    Dxy     0.0111942
  AL1G37410  1687    UKScandinavia_2n  CESiberia_2n  711    Dxy     0.0151671
  AL1G37410  1687    UKScandinavia_2n  PUWS_4n       710    Dxy     0.014769

# took 3.6s
```

### Special case: numerous very short BED entries (e.g. single sites)

Sometimes it is necessary to analyze a subset of positions from a region (e.g. fourfold or zerofold sites in every gene). Going the normal `-b` way can take too much time due to an enormous number of `tabix` queries to be run. For this case, we have added the `-B` option that makes use of the `tabix -T` option. It aggregates adjacent small BED entries into bigger regions that are queried for, and the smaller regions are then retrieved using scanning rather than indexing.

Example below was made with [`degenotate`](https://github.com/harvardinformatics/degenotate). At preparation step, `degeneracy-all-sites.bed` is made using `degenotate` with annotation file and reference genome sequence. Then following steps are needed to extract 0-folds and 4-folds and calculate genewise $π$ and $D_{xy}$ from them:

```console
cd piawka/examples/degenotate

# Extract 0fold and 4fold BED lines, remove position info attached to gene name by degenotate
awk -v OFS="\t" '$5==0 { sub(/:[0-9]+$/, "", $4); print $0 }' degeneracy-all-sites.bed > zerofolds.bed
awk -v OFS="\t" '$5==4 { sub(/:[0-9]+$/, "", $4); print $0 }' degeneracy-all-sites.bed > fourfolds.bed

piawka -v ../alyrata_scaff_1_10000k-10500k.vcf.gz -g ../groups.tsv -B zerofolds.bed -b ../genes.bed -j 5
piawka -v ../alyrata_scaff_1_10000k-10500k.vcf.gz —g ../groups.tsv -B fourfolds.bed -b ../genes.bed -j 5

# very long output; last stage takes 1.9s for zerofolds.bed
```

Note that for smaller `--targets` files it is also possible to omit the second `-b` BED file to let `piawka` aggregate the regions itself, but it might take more time.