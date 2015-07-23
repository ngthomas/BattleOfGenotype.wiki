


# Installation
The RNFtools are installed in the `megabox` server.

 prerequisite:
 * Python 3.2+ [checked] `python3 --version`
 The current `python` is initially soft linked to python2.7 so that it is necessary to relink it.
```
tng@swc-megabox-dt:~/src/rnftools$ sudo rm /usr/bin/python
tng@swc-megabox-dt:~/src/rnftools$ sudo ln -s /usr/bin/python3.4 /usr/bin/python
``` 
 * GCC 4.7+ [checked] version 4.8.4
 * zlib library [checked] 

```sudo apt-get install python-dev libxml2-dev libxslt-dev python3-dev```

## Install via git or pip
```bash
# I need to reinstall [pip](https://pip.pypa.io/en/latest/installing.html) for python3.4 
pip install rnftools
git clone git://github.com/karel-brinda/rnftools
cd rnftools
sudo ./install.sh

tng@swc-megabox-dt:~/src/rnftools$ pwd
/home/tng/src/rnftools
```

