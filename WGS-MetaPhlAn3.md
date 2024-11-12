# Required Packages

* MetaPhlAn3

# Method

## Make folders
```
mkdir metaphlan_out
mkdir metaphlan_out_species
```

## run MetaPhlAn
change input to kneaddata or bowtie cat reads folder. Requires list of filenames as input.

`parallel -j 4 --eta 'metaphlan --input_type fastq --bowtie2db /scratch/benfish/benfish/CHOCOPhlAn_201901/ -t rel_ab_w_read_stats --unknown_estimation -o metaphlan_out/{.}.mpa kneaddata_cat_reads/{}.fastq' :::: filenames.txt`

## Get only species level annotations
MetaPhlAn3 uses clade specific marker genes. This means the output contains all taxonomic levels. To subset this to only species for ease of downstream analysis, use the following:

`for i in $(cat filenames.txt); do sed '5q;d' metaphlan_out_3/$i.mpa > metaphlan_out_trim/$i.tsv; grep "|s__" metaphlan_out/$i.mpa >> metaphlan_out_species/$i.tsv; done`