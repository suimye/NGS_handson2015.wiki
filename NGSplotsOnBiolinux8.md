##Ngsplotのbiolinux8でのinstall
http://drive.google.com/drive/search?q=ngsplot
[Ngsplot-2.47をDL](https://drive.google.com/folderview?id=0B1PVLadG_dCKN1liNFY0MVM1Ulk&usp=sharing)

```
mkdir ~/tools
mv ~/Downloads/ ~/tools
cd ~/tools
tar xzvf ngsplot-2.47.tar.gz
```

#####pathを通す

```
echo 'export PATH=~/tools/ngsplot/bin:$PATH' >>~/.bashrc
echo 'export NGSPLOT=~/tools/ngsplot' >>~/.bashrc
```

#####pathを有効にする
```
source ~/.bashrc
```

R

#updateもすべてYes
```
source("http://bioconductor.org/biocLite.R")
#install.packages("doMC")は、bioconductorに移行しているので通らない
biocLite("doMC")
biocLite("caTools", dep=T)
#install.packages("utils", dep=T)
R3.0以降はutilsは、必要ない
source("http://bioconductor.org/biocLite.R")
biocLite("ShortRead")
biocLite("BSgenome")
biocLite("doMC")

```
BitSeq

```
####
* DONE (GenomeInfoDb)

The downloaded source packages are in
	‘/tmp/RtmpoZ1j1c/downloaded_packages’
Warning message:
In install.packages(update[instlib == l, "Package"], l, contriburl = contriburl,  :
  installation of package ‘BitSeq’ had non-zero exit status

```
####
```
iu@bio[ctcf] ngsplotdb.py list                                 [ 6:25午後]
ID   Assembly Species      EnsVer   NPVer    InstalledFeatures            
hg19 GRCh37   homo_sapiens 74.0     3.0      cgi,exon,genebody,tss,tes 

```

####
  -FL  Fragment length used to calculate physical coverage(default=150)

```
ngs.plot.r -G hg19 -R genebody -C sample.uq.bam -O CTCF.genebody -T CTCF -L3000 -FL 200
```

R version 3.2.0 (2015-04-16) -- "Full of Ingredients"

```
Loading R libraries..Installing package into ‘/home/iu/R/x86_64-pc-linux-gnu-library/3.2’
(as ‘lib’ is unspecified)
Error in contrib.url(repos, type) : 
  trying to use CRAN without setting a mirror
Calls: install.packages -> grep -> contrib.url
In addition: Warning message:
In library(package, lib.loc = lib.loc, character.only = TRUE, logical.return = TRUE,  :
  there is no package called ‘doMC’
Execution halted

china2
```
 install.packages("doMC")
Installing package into ‘/home/iu/R/x86_64-pc-linux-gnu-library/3.2’
(as ‘lib’ is unspecified)
--- Please select a CRAN mirror for use in this session ---
also installing the dependencies ‘foreach’, ‘iterators’

trying URL 'http://mirror.bjtu.edu.cn/cran/src/contrib/foreach_1.4.2.tar.gz'
Content type 'application/octet-stream' length 359739 bytes (351 KB)
==================================================
downloaded 351 KB

trying URL 'http://mirror.bjtu.edu.cn/cran/src/contrib/iterators_1.0.7.tar.gz'
Content type 'application/octet-stream' length 289453 bytes (282 KB)
==================================================
downloaded 282 KB

trying URL 'http://mirror.bjtu.edu.cn/cran/src/contrib/doMC_1.3.3.tar.gz'
Content type 'application/octet-stream' length 147163 bytes (143 KB)
==================================================
downloaded 143 KB

* installing *source* package ‘iterators’ ...
** package ‘iterators’ successfully unpacked and MD5 sums checked
** R
** inst
** preparing package for lazy loading
** help
*** installing help indices
** building package indices
** installing vignettes
** testing if installed package can be loaded
* DONE (iterators)
* installing *source* package ‘foreach’ ...
** package ‘foreach’ successfully unpacked and MD5 sums checked
** R
** demo
** inst
** preparing package for lazy loading
** help
*** installing help indices
** building package indices
** installing vignettes
** testing if installed package can be loaded
* DONE (foreach)
* installing *source* package ‘doMC’ ...
** package ‘doMC’ successfully unpacked and MD5 sums checked
** R
** demo
** inst
** preparing package for lazy loading
** help
*** installing help indices
** building package indices
** installing vignettes
** testing if installed package can be loaded
* DONE (doMC)

The downloaded source packages are in
	‘/tmp/Rtmpbr36B5/downloaded_packages’

```


```
>  library("doMC")
Loading required package: foreach
foreach: simple, scalable parallel programming from Revolution Analytics
Use Revolution R for scalability, fault tolerance and more.
http://www.revolutionanalytics.com
Loading required package: iterators
Loading required package: parallel

```
[bam_index_build2] fail to index the BAM file.
Error in FUN(X[[i]], ...) : failed to build index
  file: sample.uq.bam
Calls: headerIndexBam ... indexBam -> sapply -> sapply -> lapply -> FUN -> .Call
Execution halted
```
```
samtools index sample.uq.bam 
#sort sitenai to okorareru
#moshikashite sorega gen in 

iu@bio[ctcf] ngs.plot.r -G hg19 -R genebody -C sample.uq.sort.bam -O CTCF.genebody -T CTCF -L 3000 -FL 200


```
iu@bio[ctcf] ngs.plot.r -G hg19 -R genebody -C sample.uq.sort.bam -O CTCF.genebody -T CTCF -L 3000 -FL 200
Configuring variables...
Using database:
/home/iu/tool/ngsplot/database/hg19/hg19.ensembl.genebody.protein_coding.RData
Done
Loading R libraries.....Done
Analyze bam files and calculate coverageWarning message:
'isNotPrimaryRead' is deprecated.
Use 'isSecondaryAlignment' instead.
See help("Deprecated") 
...........................................................................................................................................................................................................Done
Plotting figures...Done
Saving results...Done
Wrapping results up...Done
All done. Cheers!


