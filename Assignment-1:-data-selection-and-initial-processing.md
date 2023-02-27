# Data Selection
* The following code is used in step 1 to choose my GEO dataset from GEOmetadb

```
library(GEOquery)
library(knitr)
gds<-getGEO("GSE217567",GSEMatrix=FALSE)
#kable(data.frame(head(GEOquery::Meta(gds))), format = "html")
sfiles = getGEOSuppFiles('GSE217567')
fnames = rownames(sfiles)
smo_exp = read.delim(fnames[1],header=TRUE,check.names = FALSE)
summary(smo_exp)
```
* The results are listed below:
```
##      Gene              Vector-1         Vector-2         Vector-3       
##  Length:25067       Min.   :     0   Min.   :     0   Min.   :     0.0  
##  Class :character   1st Qu.:     0   1st Qu.:     0   1st Qu.:     0.0  
##  Mode  :character   Median :    15   Median :    14   Median :    14.0  
##                     Mean   :  1261   Mean   :  1275   Mean   :  1215.3  
##                     3rd Qu.:   922   3rd Qu.:   938   3rd Qu.:   883.5  
##                     Max.   :454998   Max.   :517500   Max.   :462866.0  
##     CEP120-1         CEP120-2         CEP120-3     
##  Min.   :     0   Min.   :     0   Min.   :     0  
##  1st Qu.:     0   1st Qu.:     0   1st Qu.:     0  
##  Median :    16   Median :    18   Median :    18  
##  Mean   :  1376   Mean   :  1409   Mean   :  1548  
##  3rd Qu.:  1021   3rd Qu.:  1068   3rd Qu.:  1112  
##  Max.   :477710   Max.   :503742   Max.   :598134
```
* There are 6 samples in this data set. The first column represents the Gene symbol. My data has been mapped to HUGO Symbol. So I needn't to do this step."Vector1-3" represent control and "CEP1201-3" represent case.

# Data Accessing, Cleaning, Mapping, and the Normalization
* See the R notebook: [assignment 1 html](https://github.com/bcb420-2023/Yue_Zhou/blob/main/assignment1.html)

# Conclusion and Outlook
* The quality of the data very much affects the subsequent analysis. For differential gene analysis, it is very important to filter low-expressed genes.
* The raw count can only represent the raw level of gene expression, and normalization is necessary to remove batch effects and experimental errors between samples.
