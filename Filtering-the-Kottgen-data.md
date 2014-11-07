In Yang et al (2012) they filtered the GIANT dataset before use by 

1. calculating the effective sample size for each SNP and excluding those with effective sample sizes >2 SD from the mean. 

2. excluding SNPs with MAF of <0.01


To replicate the filtering based on MAF I quickly used the subset function in R.   
``Kottgen_urate_MAF_filtered<-subset(kottgen_urate, Freq1>=0.01)   
Kottgen_urate_MAF_filtered2<-subset(Kottgen_urate_MAF_filtered, Freq1<=0.99)   
write.table(Kottgen_urate_MAF_filtered2, file="Kottgen_URATE_MAF_filtered.txt", row.names=F, quote=F, sep="\t")``   

make this file compatible GCTA. Alleles to UPPERCASE. save as .ma using text wrangler.

To replicate the filtering on effective sample size I ran all of the chromosomes (1-22) through a single round of conditional analysis in GCTA using the first SNP from each chromosome as the conditional SNP. 

1. manually created a list of the first SNP on each chromosome based on the Kottgen Data. Saved as chrcond.snplist.

2. run GCTA conditional test on each CHR. 

``for i in $(seq 1 22);  do ../src/gcta_1.24.4/gcta64 --bfile aricEur_bg_hwe --chr $i --maf 0.01 --keep kp_ARIC_u6654.list --cojo-file Kottgen_URATE_MAF_filtered.ma --cojo-cond chrcond.snplist --out kottgen_urate_6nov_chr$i; done``

3. compile all the individual chromosome files into one. using unix   
``cat $(ls kottgen_urate*.cma.cojo)>kottgenfornhat.txt``

4. load kottgenfornhat into R and determine mean and sd from the column "n".   
``mean(kottgenfornhat$n)
sd(kottgenfornhat$n)``

5. filter SNPs based on mean + or - 2SD. 

``Kottgen_n_filtered1<-subset(kottgenfornhat, n>=78415.02)   
Kottgen_n_filtered2<-subset(Kottgen_n_filtered1, n<=130062)``


6. To filter Kottgen_URATE_MAF_filtered.txt or Kottgen_urate_MAF_filtered2 to remove the same SNPs. Merge Kottgen_urate_MAF_filtered2 and Kottgen_n_filtered2 then only write the relevant columns to a file. 

``kottgen_filtered<-merge(Kottgen_urate_MAF_filtered2,Kottgen_n_filtered2, by.x="MarkerName", by.y="SNP")   
write.table(Kottgen_filtered[,c("MarkerName", "ALlele1", "Allele2", "Freq1", "Effect", "StdErr", "P.value", "TotalSampleSize")], file="Kottgen_URATE_filtered_MAF_n.txt", quote=FALSE,row.names=FALSE,sep="\t")``
