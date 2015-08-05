##Ngsplotのbiolinux8でのinstall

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