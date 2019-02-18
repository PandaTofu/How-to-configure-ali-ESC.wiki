## Install dependencies
yum install -y gcc patch libffi-devel python-devel zlib-devel bzip2-devel openssl-devel ncurses-devel sqlite-devel readline-devel tk-devel gdbm-devel db4-devel libpcap-devel xz-devel

## Download python3.5
wget https://www.python.org/ftp/python/3.5.6/Python-3.5.6.tgz

## Install python3.5
cd Python-3.5.6

./configure --prefix=/usr/local/python35

make

make install

## Create soft link
rm /bin/python
ln -s /usr/local/python35/bin/python3.5 /bin/python

## Validate python version
Type **python** to check if the python version is python3.5.x

## Extra works
* Make yum works.

  _Due to yum is based on python2.7, but python3.5 is not backward compatible. To fix this problem, we need to change yum script_

  Edit the below scripts to modify python path from /usr/bin/python to **/usr/bin/python2.7**

  /usr/bin/yum

  /usr/libexec/urlgrabber-ext-down

* Change pip import path to python3.5

  Edit /usr/bin/pip and modify python path to **/usr/bin/python**