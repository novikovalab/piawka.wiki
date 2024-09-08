By default, `piawka` reports `pixy`-like π and Dxy that weighs sites by the amount of available data:

$$ π_{pixy}, Dxy_{pixy} = { \sum^n N_{diff} \over \sum^n N_{comp} } $$

Where $N_{diff}$ and $N_{comp}$ denote numbers of differences versus comparisons (within-group for π, between groups for Dxy, missing haplotypes excluded) and $n$ stands for the number of sites used for calculation. This means that only one division per VCF file is performed after numerators and denominators from all sites are summarized. This metric gives lower weight to sites with fewer genotyped alleles (i.e. fewer possible comparisons) and should be more robust against missing data.

With option `PIXY=0`, `piawka` will calculate **unweighted**[^2] π and Dxy like this:

[^2]: also confusingly called "average weighted" in some papers.

$$ π_{w}, Dxy_{w} = { { \sum^n { N_{diff} \over N_{comp} } } \over n } $$

This metric might give unpredictable values at sites with lots of missing data, so in this case we deliberately chose to only use sites with >50% alleles genotyped in the current group (the threshold can be changed via the `MIS` option).