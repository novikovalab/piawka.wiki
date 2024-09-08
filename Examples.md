You can try `piawka` with the (part of) genomic variant data we made for Siberian *Arabidopsis lyrata* populations. `alyrata_scaff_1_10000k-10500k.vcf.gz` contains data for diploids and polyploids with various amounts of missing data split into several admixture groups defined in `groups.tsv` file. There are ~0.5M sites and 4 groups.

The following lazy time tests were run on a Lenovo laptop with a 12th gen Core i7 and an SSD (it matters because `piawka` performance is often IO-bound).

Software versions used for testing: `bcftools==1.19`, `parallel==20230822`, `mawk==1.3.4`, `piawka==0.7.5`.

### Single-threaded execution (pure AWK)

In the most simple case, one would calculate summary pi and Dxy for each group and combination of groups for the entire region covered by the VCF file using site-weighted pi like this:

```bash
cd ./examples
vcf=alyrata_scaff_1_10000k-10500k.vcf.gz
grp=groups.tsv
out=piawka.tsv

time zcat $vcf | piawka $grp - > $out
column -t $out
```

The output is:

```
real    0m9.768s
user    0m11.263s
sys     0m0.617s

scaffold_1_9999942_10500000  289790  UKScandinavia_2n  .             289710  pi_pixy   0.00844215
scaffold_1_9999942_10500000  289790  PUWS_4n           .             289614  pi_pixy   0.00893565
scaffold_1_9999942_10500000  289790  CESiberia_2n      .             289676  pi_pixy   0.00749526
scaffold_1_9999942_10500000  289790  LE_2n             .             289658  pi_pixy   0.00746886
scaffold_1_9999942_10500000  289790  PUWS_4n           CESiberia_2n  289475  dxy_pixy  0.00954623
scaffold_1_9999942_10500000  289790  UKScandinavia_2n  CESiberia_2n  289507  dxy_pixy  0.0127503
scaffold_1_9999942_10500000  289790  UKScandinavia_2n  PUWS_4n       289448  dxy_pixy  0.0124935
scaffold_1_9999942_10500000  289790  LE_2n             CESiberia_2n  289518  dxy_pixy  0.00882309
scaffold_1_9999942_10500000  289790  UKScandinavia_2n  LE_2n         289495  dxy_pixy  0.0125041
scaffold_1_9999942_10500000  289790  PUWS_4n           LE_2n         289464  dxy_pixy  0.00930029
```

### Parallel execution (with GNU `parallel`)

Now, let's test the parallel VCF reading:

```bash
vcf=alyrata_scaff_1_10000k-10500k.vcf.gz
grp=groups.tsv
out2=piawka_blks.tsv

time piawka_par.sh -a "-j20" -g $grp -v $vcf > $out2

#real    0m3.552s
#user    0m17.537s
#sys     0m4.275s
```

The speed up is bigger with real-world huge files but is obvious here as well.

The output is the same, though lines may be shuffled. With `PIXY=0` averaging gets imprecise because `nUsed`-weighted mean of per-block statistics is taken. By default, first column is set to the name of the analyzed file.

A common usecase is running `piawka` for a set of genomic regions (genes or windows). Having a BED file with these regions (like example `genes.bed`) at hand and helper tools like `bcftools` GNU `parallel` installed, this can be parallelized like:

```bash
vcf=alyrata_scaff_1_10000k-10500k.vcf.gz
grp=groups.tsv
bed=genes.bed
out3=piawka_genes.tsv

time piawka_par.sh -a "-j20" -b $bed -g $grp -v $vcf > $out3

head -5 $out3 | column -t
```

Parallel reading works even better with a BED file because tabix indexing is put to use; the test dataset is too small to show it in a convincing way though. And we get stats for all of the genes in under three seconds:

```
real    0m2.921s
user    0m18.361s
sys     0m14.211s

AL5G20950  107  UKScandinavia_2n  .             107  pi_pixy   0.00589623
AL5G20950  107  PUWS_4n           .             107  pi_pixy   0.00366512
AL5G20950  107  CESiberia_2n      .             106  pi_pixy   0.00764818
AL5G20950  107  LE_2n             .             107  pi_pixy   0.0112503
AL5G20950  107  PUWS_4n           CESiberia_2n  106  dxy_pixy  0.00548654
. . .
```

### Advanced example: genewise 4-fold and 0-fold sites' pi and Dxy

One can limit calculations to synonymous/non-synonymous sites inferred using an external tool. Example below was made with [`degenotate`](https://github.com/harvardinformatics/degenotate). At preparation step, `degeneracy-all-sites.bed` is made using `degenotate` with annotation file and reference genome sequence[^2]. Then following steps are needed to extract 0-folds and 4-folds and calculate genewise pi and dxy from them:

[^2]: I was using [`liftoff`](https://github.com/agshumate/Liftoff) annotation that lacks phase info so I had to sanitize it first with `agat_sp_fix_cds_phase.pl` from [AGAT toolkit](https://github.com/NBISweden/AGAT). Details [here](https://github.com/harvardinformatics/degenotate/issues/32).

```bash
cd examples/degenotate
vcf=../alyrata_scaff_1_10000k-10500k.vcf.gz
grp=../groups.tsv

# Extract 0fold and 4fold BED lines, remove position info attached to gene name by degenotate
awk -v OFS="\t" '$5==0 { sub(/:[0-9]+$/, "", $4); print $0 }' degeneracy-all-sites.bed > zerofolds.bed
awk -v OFS="\t" '$5==4 { sub(/:[0-9]+$/, "", $4); print $0 }' degeneracy-all-sites.bed > fourfolds.bed

# Get arrays of gene names encountered in BED files
zerogenes=( $( cut -f4 zerofolds.bed | sort | uniq ) )
fourgenes=( $( cut -f4 fourfolds.bed | sort | uniq ) )

# Get gene by mRNA BED, extract needed sites and feed to piawka, name loci as genes
# Make sure `grep -w gene_name` does always filter out one gene in your case too
# Then two commands below take ~3 sec each
parallel -j20 \
  tabix -R \<\( grep -w {} ../mRNA.bed \) -T \<\( grep -w {} zerofolds.bed \| cut -f1,3 \) $vcf \| \
  piawka LOCUS={} $grp - > piawka_zerofolds.tsv ::: ${zerogenes[@]} 

parallel -j20 \
  tabix -R \<\( grep -w {} ../mRNA.bed \) -T \<\( grep -w {} fourfolds.bed \| cut -f1,3 \) $vcf \| \
  piawka LOCUS={} $grp - > piawka_fourfolds.tsv ::: ${fourgenes[@]}
```

Note that we sliced the VCF using both big (-R) "regions" and small (-T) "targets". This method turns out to speed up data extraction 100-fold! We benefit a lot from this dark magic because IO is our main bottleneck. Without regions (or using targets as regions) handling BED files with many small regions gets very slow.
