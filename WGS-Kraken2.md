# Required Packages

* Kraken2
* kraken-biom


# Method

## Prepare folders
```
mkdir kraken2
mkdir bracken
mkdir krakenbiom
```


## Run Kraken2
Be sure to adjust the path following `:::` to either `kneaddata_cat_reads `or `bowtie_cat_reads`

`parallel -j 4 --eta 'kraken2 --db RefSeqV214_5Oct2022_AllBacArcVir_CompEuk_KrakOther --threads 10 --output kraken2/{1/.}.kraken --report kraken2/{1/.}.kreport --memory-mapping --use-names --confidence 0 {1}' ::: kneaddata_cat_reads/*.fastq`

## Run Bracken
Be sure to only match Kraken2 output and not Bracken output with parallel input

`parallel -j 4 --eta 'bracken -d RefSeqV214_5Oct2022_AllBacArcVir_CompEuk_KrakOther -i {} -o bracken/{/.}.species.bracken -r 100 -l S -t 1' ::: kraken2/*.kreport`



## Run kraken-biom
First, copy the `*_bracken_species.kreport` files to the `krakenbiom` folder

`cp kraken2/*_bracken_species.kreport krakenbiom/`

Rename files in this folder if desired. File names must match first column of metadata tsv file.

Run kraken-biom:

`kraken-biom -k krakenbiom/ -o output.biom -m 2metadata.tsv --fmt json`


