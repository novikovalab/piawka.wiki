# Scripts to make groups files

> Alternatively, use `bcftools query -l` to get a list of samples in a VCF file.

## All samples belong to one group

```bash
tabix -H file.vcf.gz | gawk -F"\t" '/#CHROM/{for (i=10;i<=NF;i++) print $i, "the_only_group"}' 
```

## Each sample is on its own

```bash
tabix -H file.vcf.gz | gawk -F"\t" '/#CHROM/{for (i=10;i<=NF;i++) print $i, $i}' 
```

# Make NEXUS matrix of Dxy distances and a phylogenetic network

Save the following script as `piawka2nexus.awk`:

```awk
#!/bin/awk -f

# Convert piawka Dxy values into NEXUS distance matrix.
# Input is piawka output (only lines with Dxy).
# If loci are many, weighted average is taken.
# This version produces output identical to R function phangorn::write.nexus.dist()

BEGIN{
  OFS="\t"
}

seenheader || $1 != "locus" { seenheader++ }

seenheader {
  dist[$3,$4]+=( $9 ? $8 : $7 )
  scal[$3,$4]+=( $9 ? $9 : 1 )
}

END {
  for (i in dist) {
    s=index(i, SUBSEP)
    s1=substr(i,1,s-1)
    s2=substr(i,s+1)
    if (!(s1 in wasfirst)) { nsamples++; wasfirst[s1]=0 }
    if (!(s2 in wasfirst)) { nsamples++; wasfirst[s2]=0 }
    wasfirst[s1]++
  }
  for (i in wasfirst) { sortfirst[wasfirst[i]]=i }
  print "#NEXUS"
  print ""
  print "BEGIN TAXA;"
  print "\tDIMENSIONS ntax="nsamples";"
  printf "\tTAXLABELS";
  for (i=0;i<nsamples;i++) { printf " %s", sortfirst[i] }
  print " ;"
  print "END;"
  print ""
  print "BEGIN DISTANCES;"
  print "\tDIMENSIONS ntax="nsamples";" # needed for spectre to work
  print "\tFORMAT TRIANGLE = LOWER LABELS = LEFT;" # labels=left needed for spectre to work
  print "\tMatrix"
  for(i=0;i<nsamples;i++) {
    printf("\t%s", sortfirst[i])
    for(j=0;j<i;j++) { 
      printf(" %.6f", dist[sortfirst[i],sortfirst[i-j-1]] / scal[sortfirst[i],sortfirst[i-j-1]]) 
    }
    print " 0.000000"
  }
  print "\t;"
  print "END;"
}
```

Then one could use [spectre](https://github.com/maplesond/spectre) to make networks in command line like:

```bash
piawka --nopi -v file.vcf.gz -g groups.tsv > dist.nex
netmake -o neighbornet dist.nex
```