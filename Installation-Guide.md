## Installation Guide

* [FreeBayes](https://github.com/ekg/freebayes)

``` bash
tng@swc-megabox-dt:~/src$ pwd
/home/tng/src

git clone --recursive git://github.com/ekg/freebayes.git //make a copy from main repo
cd freebayes
git checkout v0.9.20 && git submodule update --recursive
make  //compiling
```