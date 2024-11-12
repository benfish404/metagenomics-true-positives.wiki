# Required Packages

* samtools
* bbmap
* kneaddata and/or bowtie2


# Method

## Prepare folders

```
mkdir sam_files
mkdir bbmap_reformat
mkdir bbmap_repair
mkdir kneaddata #or mkdir bowtie2
mkdir kneaddata_cat_reads #or bowtie_cat_reads

```

## Reformat and repair extracted reads

`parallel -j 4 --eta "reformat.sh in={} out=bbmap_reformat/{/.}.fq primaryonly overwrite" ::: sam_files/*.sam`

`parallel -j 4 --eta "repair.sh in={} out1=bbmap_repair/{/.}_R1.fastq out2=bbmap_repair/{/.}_R2.fastq ain overwrite" ::: bbmap_reformat/*.fq`

If necessary, add slash to read headers

`parallel -j 4 --eta --link "sed -i '1~4 s/$/\/1/g' {1}; sed -i '1~4 s/$/\/2/g' {2}" ::: bbmap_repair/*R1.fastq ::: bbmap_repair/*R2.fastq`

## Run KneadData or Bowtie2
the `echo` portion of the command is used to trim the read names. Use the `-c` parameter of `cut` to dictate the name length.

**KneadData**


`
parallel -j 4 --eta 'f=$(echo {} | rev | cut -c 10- | rev); kneaddata -i1 $(echo -n $f)_R1.fastq -i2 $(echo -n $f)_R2.fastq -o kneaddata/ --reference-db GRCh38_PhiX --threads 12 --remove-intermediate-output --trimmomatic Trimmomatic-0.39 --max-memory 8000m --reorder' ::: bbmap_repair/*R1.fastq
`

The `-S /dev/null` prevents output of reads which map to the human genome.

**Bowtie2**

`
parallel -j 4 --eta 'f=$(echo {/} | rev | cut -c 10- | rev); bowtie2 -x GRCh38.p14_bt2 -1 bbmap_repair/$(echo -n $f)_R1.fastq -2 bbmap_repair/$(echo -n $f)_R2.fastq bowtie2 -S /dev/null --threads 12 --dovetail --local --very-sensitive-local --mm --reorder --un-conc bowtie2/$(echo -n $f)%.fastq' ::: bbmap_repair/*_R1.fastq
`

The `-S /dev/null` prevents output of reads which map to the human genome.

## Concatenate reads

With a list of filenames, concatenate the output reads.

If used KneadData:

`parallel -j 8 --eta 'cat kneaddata/{}*paired_contam* > kneaddata_cat_reads/{}.fastq' :::: filenames.txt`

If used Bowtie2:

`parallel -j 8 --eta 'cat bowtie2/{}* > bowtie_cat_reads/{}.fastq' :::: filenames.txt`













