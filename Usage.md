# Basic usage

To get help, run `piawka` without any arguments:

```bash
piawka
```

`piawka` works with decompressed VCF files. The easiest way to use it is streaming the VCF file via stdin:

```bash
piawka [OPTIONS] groups_file <( zcat file.vcf.gz ) > piawka_pi-dxy.tsv
```

If you want to parallelize the counting and have GNU parallel installed, try our wrapper script:

```bash
# Parallelize VCF reading and count summary statistics for entire file
piawka_par.sh -a parallel_options -g groups_file -p piawka_options -v vcf_gz

# Split VCF by BED regions and count stats for each region in parallel
piawka_par.sh -a parallel_options -g groups_file -p piawka_options -v vcf_gz -b bed_file
```

See [Options](#options) and [Examples](#example-data) for further details.

# Input files

 - a **VCF file**: it is most sensible to include invariant sites for an unbiased estimation of π and Dxy. Consult the well-written [guide](https://pixy.readthedocs.io/en/latest/generating_invar/generating_invar.html) by `pixy` authors. `piawka` only looks at what looks like discrete genotype calls, so any cell can have any imaginable number of genotypes. Regardless of the calculation method, `piawka` does not make assumptions about missing genotype calls and does not include them in the calculation (see why this is good [here](https://pixy.readthedocs.io/en/latest/about.html)). `piawka` parses multiallelic sites but does not parse sites with indels.
 - a **groups file**: this is a 2-column TSV file with no header, first column being the sample IDs from the VCF and the second being the group ID. `piawka` can handle arbitrary number of groups. If a sample from the VCF file is missing in the groups file, it will not be used for calculation. Groups file can also contain non-existent sample IDs, they will not be considered.

# Options

Options are provided as KEY=value pairs (no spaces around the `=` sign!) before input files. Flags can be set to 1 (true) or 0 (false). Following options exist:

 - `DXY=1` (default): output Dxy values along with pi values.
 - `PIXY=1` (default) : use the missingness-based site weighting as in [`pixy`](https://github.com/ksamuk/pixy). Might be better for groups with lots (>10%) of missing data according to [this paper](https://doi.org/10.1111/1755-0998.13707). `piawka` results might be slightly different (and more precise) because here we also make use of sites marked as multiallelic if they have two alleles in a given group. Full convergence with `pixy` can be enforced by filtering out multiallelic sites before running `piawka` (e.g. `bcftools view -M2 file.vcf.gz`), or I can make it an option if there is demand for that.
 - `MULT=1` (experimental) : counts pi and Dxy including multiallelic sites. Default is biallelic sites only. **Note that behavior of multiallelic sites diversity is less well-described, use at own risk!**
 - `PERSITE=1` : returns per-site estimates instead of default VCF-wide average. Note that adding `PIXY=0` will not make any difference in this case.
 - `LOCUS="locus_name"` : the name of the locus in the output. Meaningless with `PERSITE=1`. Default is "chr\_start\_end" for each chromosome encountered.
 - `HET=1` : output heterozygosity, i.e. within-sample pi values. All samples present in the first column of `groups_file` are used, the second column is ignored. Same is running `piawka DXY=0` with single-sample groups but much more efficient. Ignores `DXY=1`.
 - `FST=XXX` or `FST=1` (experimental) : output Fst values for population pairs. Sets `DXY=1`. **Note that Fst behavior is less well-described in presence of missing data!** Therefore, consider comparing results with `PIXY=0` and `PIXY=1`. Following alternatives exist: 
    - `HUD` (default) -- Hudson (1992) after Bhatia et al. (2013);
    - `WC` -- Weir and Cockerham (1984) as interpreted by Bhatia et al. (2013).
 - `MIS=0.5` : maximum share of missing data at a site for a group to be considered. Supposed to be a number between 0 and 1; default 0.5 if `PIXY=0` and 1 otherwise.
 - `VERBOSE=1` : appends numerator, denominator, nGenotypes and nMissing to output as 8th-11th columns respectively. For pi and Dxy with `PIXY=0`, numerator is the sum of metric values across the VCF and denominator = nUsed.
 - `NSITES=1000` : length of the analyzed locus. Knowing it is useful to check the genotyping quality at the locus. By default it is guessed from the VCF CHROM and POS fields, but it can be also passed via command line to improve accuracy when some VCF lines are expected to be missing.
 - `TAJLIKE=1` (experimental): calculate Tajima's D-like statistic. With `MIS=0` it is identical to Tajima's D calculated over sites with no missing data. It corrects for missing data using [Ferretti](http://dx.doi.org/10.1534/genetics.112.139949)-like adjustment of theta-W and differences in expected numbers of segregating sites under different sample sizes as derived by Tajima. The result seems to be centered around the "true" Tajima's D value under a broad range of missing data percentages, but its variance should be broader. Thus, statistical significance of deviation is harder to estimate (maybe jackknife/bootstrap?) **Not to be used with mixed-ploidy groups!** 
 - `RHO=1` : calculates Ronfort (1998)'s $\rho$, a ploidy-corrected divergence metric that is best fit for comparing different-ploidy populations. **Not to be used with mixed-ploidy groups!** 

Helper `parallel` script `piawka_par.sh` accepts following options:

- `-a parallel_options` : a string of space-separated options for GNU parallel (e.g. `-a "-j20"`)
- `-b bed_file` : the BED file with regions to analyze in parallel jobs.
              If it contains 4+ columns, the 4th is passed as the locus name (LOCUS) to piawka.
 - `-g grp_file` : the groups file for `piawka`.
 - `-p piawka_options` : a string of space-separated options for piawka (e.g. -p "PIXY=1 MULT=1"). *Note that with `piawka_par.sh` the LOCUS value, if provided, will be overridden.* With `piawka_par.sh`, by default `LOCUS` is set to the basename of the VCF file.
 - `-v vcf_gz` : the *compressed* VCF file for `piawka`.

Here are examples of useful `parallel` options to be passed as `-a parallel_options`:

 - `-j 20` : number of parallel jobs (defaults to available CPUs)
 - `--bar` : display progress bar (the share of processed regions) in `stderr`.

Check the [`parallel` tutorial](https://www.gnu.org/software/parallel/parallel_tutorial.html) for more details on GNU `parallel`.

### Output

`piawka` outputs a long-format table with no header and following columns:

 - **locus** : either genomic position of analyzed locus or custom `LOCUS` value.
 - **nSites** : the length of the region in the analyzed VCF file. Can be passed via the `NSITES` argument.
 - **pop1** : analyzed group 1
 - **pop2** : `.` for pi values or group 2 for Dxy and Fst values
 - **nUsed** : number of sites used for pi calculation (i.e. SNPs and invariant sites; for weighted pi or dxy these should also pass the 50% genotyping rate threshold)
 - **metric** : pi or dxy (or "het" for heterozygosity), average weighted or `pixy`-like
 - **value** of the metric

 If `VERBOSE=1` was supplied, four additional columns are appended:

 - **numerator** of the statistic
 - **denominator**
 - **nGenotypes** : total number of called sites, with a possible maximum of ploidy * n_samples * nUsed
 - **nMissing** : total number of missing genotype calls