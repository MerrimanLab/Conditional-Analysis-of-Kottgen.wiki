to run the conditional analysis 

`-bash-4.1$ for i in $(seq 1 22);  do ../src/gcta_1.24.4/gcta64 --bfile aricEur_bg_hwe --chr $i --maf 0.01 --keep kp_ARIC_u6654.list --cojo-file Kottgen_URATE_filtered_MAF_n.ma --cojo-slct --out kottgen_urate_7nov_chr$i; done `

compile the results files 

`cat $(ls kottgen_urate_7nov*.jma.cojo)>kottgen_urate_7nov_allchr.txt`

To calculate the variance in urate explained by the SNP we use the equation from Eli (email from Tony 20th June 2014)
	r2 = beta^2 * var(X)/Var(Y)

Where Var(X) = 2p(1-p). p = frequency of the allele in kottgen. Make a column in your file for Var(x). This won't change between the initial and the joint analysis. 

Var(Y) = average variance (sd^2) from all populations involved in Kottgen (mg/dL) =  1.91201429 (made from kottgen table S1)

Make r2 columns for each the original beta and the joint beta. 

You can find the closest gene for these SNPs by creating a list and uploading it to http://www.broadinstitute.org/mammals/haploreg/haploreg.php. Change 'set options' - 'LD' to NA and 'Show position relative to' - RefSeq genes