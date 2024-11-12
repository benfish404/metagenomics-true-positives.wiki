# Required packages

* phyloseq


# Method

## Import Kraken2/Bracken .biom file

* The following steps are implemented:
* import the file
* remove the leading "X|__" from taxa names
* rename taxa table columns to taxonomic levels
* keep only data corresponding to bacteria
* prune all taxa with less than 100 occurrences across all samples


```
library(phyloseq)

data<-import_biom("~/output.biom")
data@tax_table@.Data<-substring(data@tax_table@.Data, 4)
data(data@tax_table@.Data)<-c("Kingdom", "Phylum", "Class", "Order", "Family", "Genus", "Species")

bacteria<-subset_taxa(data, Kingdom == "Bacteria")
bacteria<-prune_taxa(taxa_sums(data)>=100,tcga_lung)

```

## Import MetaPhlAn3 data and construct Phyloseq object
requires a metadata file corresponding to `.mpa` filenames.

```
##POG Lung
#import the trimmed output files that have abundance estimates
path<-"~/metaphlan_out_species"
files<-list.files(path)

#files<-head(files)

otu<-data.frame()
lineage<-c()
no_reads<-c()

for(i in 1:length(files)){
  sample<-as.character(strsplit(files[i], split = "\\.")[[1]][1])
  input<-read.delim(paste(path,"/",files[i], sep = ""),sep = "\t")
  
  if (nrow(input) > 0){
    for(j in 1:length(rownames(input))){
      id<-tail(unlist(strsplit(input[j,2], "[[:space:]]|(?=[\\Q.!?*-|\\E])", perl=TRUE)),n=1)
      est<-input[j,5]
      otu[toString(id), sample]<-est
      lineage<-c(lineage,input[j,1])
    }
  }
  else {
    #stores filenames with no reads
    no_reads<-c(no_reads,sample)
  }
}

for(i in 1:length(no_reads)){
  otu[,no_reads[i]]<-NA
}


new_order = sort(colnames(otu))
otu <- otu[, new_order]
otu[is.na(otu)] <- 0

lineage<-unique(lineage)

taxa<-data.frame(matrix(ncol = 7, nrow = 0))
for(i in 1:length(lineage)){
  x<-substr(unlist(strsplit(lineage[i], "[[:space:]]|(?=[\\Q.!?*-|\\E])", perl=TRUE)),4,100)
  x<-x[nzchar(x)]
  n<-7-length(x)
  empty<-rep("",n)
  x<-c(x,empty)
  taxa[i,]<-x
  taxa[i,7]<-unlist(strsplit(x[7], "_"))[2]
}

rownames(taxa)<-rownames(otu)
colnames(taxa) <- c("Domain", "Phylum", "Class", "Order", "Family", "Genus", "Species")

#requires metadata file
sam<-read.csv("~/metadata.csv", row.names = 1)
colnames(sam)[1]<-"Tissue"

OTU<-otu_table(as.matrix(otu), taxa_are_rows = TRUE)
TAX<-tax_table(as.matrix(taxa))
SAM<-sample_data(sam)

mpa_bacteria<-phyloseq(OTU,TAX,SAM)
mpa_bacteria<-prune_taxa(taxa_sums(mpa_data)>=100, mpa_data)
```

## Rarefy data

```
set.seed(711)
mpa_bacteria<-rarefy_even_depth(mpa_bacteria, rngseed = FALSE, sample.size = 600, trimOTUs = TRUE)
```

