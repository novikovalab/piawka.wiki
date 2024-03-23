(wiki under construction)

`piawka` is a simple command-line tool to calculate within- and between-population nucleotide diversity statistics using [VCF files](https://samtools.github.io/hts-specs/VCFv4.2.pdf). It is designed to handle discrete variant calls with:

 - arbitrary ploidy
 - missing data
 - multiallelic sites

It is written in the (very underappreciated) `awk` language, which allows for C-level speed with way less convoluted code and ensures freedom of any dependencies and compilation issues. For effective parallelization and random access to the files, we suggest using it together with the amazing tools of `GNU Parallel` and `tabix`.

 * [`piawka` philosophy]()
 * [Available statistics]()
 * [Installation]()
 * [Usage]()
    * [Input files]()
    * [Options]()
    * [Output]()
    * [Pro tips]()
 * [Examples]()
 * [Known issues]()
 * [References]()
 * [Alternatives]()
 * [Citing piawka]()

