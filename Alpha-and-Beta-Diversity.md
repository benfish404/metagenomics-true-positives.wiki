# Required Packages

* Phyloseq
* FSA
* pairwiseAdonis
* vegan

# Method


## Alpha diversity plots
uses rarefied `bacteria` phyloseq object
```
a1<-plot_richness(physeq = bacteria, x="cancer_tissue", color="cancer_tissue", measures = "Observed") +
  geom_boxplot() +
  ggtitle("Tissue Diversity") +
  theme(text = element_text(size = 20)) +
  theme(axis.text.y = element_text(size=30)) +
  theme(axis.title.x = element_blank()) +
  theme(axis.title.y = element_blank()) +
  theme(axis.text.x = element_text(size = 15, angle = 45, vjust = 1, hjust=1), plot.margin = margin(10, 10, 10, 100)) +
  theme(strip.text = element_text(size=30)) +
  ylim(NA,225) +
  theme(legend.position="none")

a1$layers <- a1$layers[-1]

a1

a2<-plot_richness(physeq = rarefied_all, x="cancer_tissue", color="cancer_tissue", measures = "Shannon") +
  geom_boxplot() +
  ggtitle("Tissue Diversity") +
  theme(text = element_text(size = 20)) +
  theme(axis.text.y = element_text(size=30)) +
  theme(axis.title.x = element_blank()) +
  theme(axis.title.y = element_blank()) +
  theme(axis.text.x = element_text(size = 15, angle = 45, vjust = 1, hjust=1), plot.margin = margin(10, 10, 10, 100)) +
  theme(strip.text = element_text(size=30)) +
  theme(legend.position="none")

a2$layers <- a2$layers[-1]

a2

alpha_div<-estimate_richness(rarefied_all, measures = c("Observed","Shannon"))
alpha_div$Tissue<-rarefied_all@sam_data$cancer_tissue

library(FSA)
dunnTest(Observed ~ Tissue, data = alpha_div, method = 'bh')
dunnTest(Shannon ~ Tissue, data = alpha_div)

```

## Beta Diversity Plots
uses rarefied `bacteria` phyloseq object

```
percentages <- transform_sample_counts(bacteria, function(x) x*100 / sum(x))



meta_ord <- ordinate(physeq = percentages, method = "PCoA", distance = "bray")
b<-plot_ordination(physeq = percentages, ordination = meta_ord, color="cancer_tissue") + theme(text = element_text(size = 20)) + stat_ellipse(type = "t", linetype = 2) + geom_point(size=5, alpha=0.5) +
  ggtitle("POG and TCGA", subtitle = "MetaPhlAn3 Tumour Diversity")

b$layers <- b$layers[-1]

b

#Permutational MANOVA (PERMANOVA) using adonis
bray_dist<-distance(percentages, method = "bray")
adonis<-adonis2(bray_dist ~ sample_data(percentages)$cancer_tissue, permutations = 100)

library(pairwiseAdonis)
#post-hoc test for adonis
pairwise<-pairwise.adonis(bray_dist, sample_data(percentages)$cancer_tissue)

p<-as.numeric(pairwise$p.value)
padj<-p.adjust(p,method = "BH", n = length(p))
psig<-c()
for(i in 1:length(padj)){
  if(padj[i]<0.05)
  {
    new_value<-"*"
  }
  else
  {
    new_value<-"NS"
  }
  psig<-c(psig,new_value)
}
pairwise_results<-data.frame(pairwise$pairs,pairwise$p.value,padj,psig)

pairwise_results
```

