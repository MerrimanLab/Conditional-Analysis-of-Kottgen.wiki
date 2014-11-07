Peter Visscher and Jian Yang provided us with their HapMap imputed ARIC reference genotypes. We have permission to use these through our authorised access agreement with dbGaP. 

We have assumed that the pre-imputation QCs have been undertaken as described in their paper. We also assume that the  post imputation HWE has been filtered as the files had HWE in their title. unfortunately there is no quick command in GCTA to include this as a filter.     
note: I did a quick check in PLINK and all but 640 SNP were within the HWE P>1x10-6 cutoff. that included all 9713 samples. once you filter this sample number down to 6654 that they kept I imagine that most of these 640 should be in HWE. But I haven't confirmed this.   
The PLINK files of the data do not contain quality scores so we can not filter for imputation quality. again assumed that this has been done.    

We used the functionality of GCTA to filter the ARIC reference for SNPs MAF<0.01 and samples based on a keep file provided by Jian Yang. 



