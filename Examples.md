You can try `piawka` with the (part of) genomic variant data we made for Siberian *Arabidopsis lyrata* populations. `alyrata_scaff_1_10000k-10500k.vcf.gz` contains data for diploids and polyploids with various amounts of missing data split into several admixture groups defined in `groups.tsv` file. There are ~0.5M sites and 4 groups.

The following lazy time tests were run on a Lenovo laptop with a 12th gen Core i7 and an SSD (it matters because `piawka` performance is often IO-bound). Software versions: `gawk==5.3.1, tabix==1.21`.

### Single-threaded execution (pure AWK)

In the most simple case, one would calculate summary pi and Dxy for each group and combination of groups for the entire region covered by the VCF file using site-weighted pi like this:

```console
$cd piawka/examples
$piawka -v alyrata_scaff_1_10000k-10500k.vcf.gz -g groups.tsv
```

### Parallel execution

```console
$piawka -v alyrata_scaff_1_10000k-10500k.vcf.gz -g groups.tsv -j 5
```

The speed up is bigger with real-world huge files but is obvious here as well.

The `nSites` values in the output can be different from the single-threaded execution because in the latter case it can be inferred from the `POS` field of the VCF file, whereas multithreaded version can only count lines.

### Calculation over multiple regions

A common usecase is running `piawka` for a set of genomic regions (genes or windows). Having a BED file with these regions (like example `genes.bed`) at hand, this can be done like:

```console
$piawka -v alyrata_scaff_1_10000k-10500k.vcf.gz -g groups.tsv -j 5
```

### Special case: numerous very short BED entries (e.g. single sites)

Sometimes it is necessary to analyze a subset of positions from a region (e.g. fourfold or zerofold sites in every gene). Going the normal `-b` way can take too much time due to an enormous number of `tabix` queries to be run. For this case, we have added the `-B` option that makes use of the `tabix -T` option. It aggregates adjacent small BED entries into bigger regions that are queried for, and the smaller regions are then retrieved using scanning rather than indexing.

Example below was made with [`degenotate`](https://github.com/harvardinformatics/degenotate). At preparation step, `degeneracy-all-sites.bed` is made using `degenotate` with annotation file and reference genome sequence. Then following steps are needed to extract 0-folds and 4-folds and calculate genewise $π$ and $D_{xy}$ from them:

```console
cd piawka/examples/degenotate

# Extract 0fold and 4fold BED lines, remove position info attached to gene name by degenotate
awk -v OFS="\t" '$5==0 { sub(/:[0-9]+$/, "", $4); print $0 }' degeneracy-all-sites.bed > zerofolds.bed
awk -v OFS="\t" '$5==4 { sub(/:[0-9]+$/, "", $4); print $0 }' degeneracy-all-sites.bed > fourfolds.bed

piawka -v alyrata_scaff_1_10000k-10500k.vcf.gz -g groups.tsv -B zerofolds.bed -j 5
piawka -v alyrata_scaff_1_10000k-10500k.vcf.gz —g groups.tsv -B fourfolds.bed -j 5
```
