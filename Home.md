(wiki under construction)

`piawka`[^1] is a simple command-line tool to calculate within- and between-population nucleotide diversity statistics using discrete variant calls from the [VCF files](https://samtools.github.io/hts-specs/VCFv4.2.pdf). Largely inspired by [`pixy`](https://github.com/ksamuk/pixy), `piawka` builds upon it in a few aspects:

[^1]: Pronounced *pi: jaf ka:* after a Russian word meaning "leech".

 - supports **arbitrary ploidy level** in the VCF files
 - can use **multiallelic SNPs**, in biallelic mode also uses multiallelic SNPs that have two alleles in the analyzed groups
 - **handles missing data** in a sensible way

Other features are

 - **small weight and portablility**, runs wherever vanilla AWK can run (Windows, macOS, Linux...) and requires no installation
 - **fast** (and can be parallelized with GNU `parallel` -- see [Usage](#usage))
 - includes additional **useful stuff** : Fst, Tajima's D-like statistic (with missing data correction), Ronfort's rho (useful for inter-ploidy divergence comparisons)

`piawka` is written in the (very underappreciated) `awk` language, which allows processing text files at near the speed of `C` but with way less convoluted code and ensures freedom of many dependencies and compilation issues. For effective parallelization and random access to the files, we suggest using it together with the amazing tools of `GNU Parallel` and `tabix`.

 * [[`piawka` philosophy]]
 * [[Available statistics]]
 * [[Installation]]
 * [[Usage]]
    * [[Input files]]
    * [[Options]]
    * [[Output]]
    * [[Pro tips]]
 * [[Examples]]
 * [[Known issues]]
 * [[References]]
 * [[Alternatives]]
 * [[Citing piawka]]

