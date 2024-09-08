This script shows all strong and weak points of being written in a simple text-processing language of `awk`. While combining high speed with not too complicated code, it lacks good error handling. It means that with corrupted inputs the script will do its best to produce *some* result silently. If you would like a more verbose solution, consider some better-developed alternatives.

For diploid VCFs, one can use [`pixy`](https://github.com/ksamuk/pixy). To make it work with polyploids, one would need to randomly sample two GT values from each cell with >2 genotypes (it should not affect diversity metrics much at the genomic scale).

For 2-, 4-, 6- and 8-ploids (however, without mixed-ploidy populations) there is a set of C scripts called [`polySV`](https://github.com/thamala/polySV) that does its job good and quick. However, it employs hard-filtering of missing data based on % of genotyped samples, which results in less data being used.

For arbitrary ploidy levels that might be arbitrarily mixed there is an R package called [`StAMPP`](https://cran.r-project.org/web/packages/stampp/index.html). Its heavy-lifting functions are written in C, but that's still an R package.
