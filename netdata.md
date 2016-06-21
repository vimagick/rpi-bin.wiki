```
$ sudo apt-get install zlib1g-dev uuid-dev libmnl-dev gcc make git autoconf autogen automake pkg-config

$ wget https://github.com/firehol/netdata/releases/download/v1.2.0/netdata-1.2.0.tar.gz
$ tar xzf netdata-1.2.0.tar.gz
$ cd netdata-1.2.0

$ mkdir -p ~/netdata/DEBIAN/
$ ./netdata-installer.sh --install ~/netdata --dont-start-it --dont-wait

$ cd ~
$ tree -F netdata
$ dpkg -b netdata netdata_1.2.0-1_armhf.deb
```

File: control

```
Package: netdata
Version: 1.2.0-1
Maintainer: noreply@easypi.info
Homepage: http://my-netdata.io
Architecture: armhf
Priority: optional
Section: net
Description: Real-time performance monitoring, done right!
```