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

* [MS](http://home.uchicago.edu/rhudson1/source/mksamples.html)

path: `tng@swc-megabox-dt:/home/tng/src/ms`

```bash
tar
tng@swc-megabox-dt:~/src/ms/msdir$ ./clms
ms.c: In function ‘main’:
ms.c:146:47: warning: ignoring return value of ‘scanf’, declared with attribute warn_unused_result [-Wunused-result]
  if( ntbs > 0 )  for( k=0; k<ntbs; k++)  scanf(" %s", tbsparamstrs[k] );
```

