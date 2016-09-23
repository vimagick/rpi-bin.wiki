<https://www.archlinux.org/packages/community/x86_64/netdata/>

```
$ sudo apt-get install -y zlib1g-dev uuid-dev libmnl-dev gcc make git autoconf autogen automake pkg-config
$ sudo apt-get install -y debhelper dh-autoreconf dh-systemd

$ wget https://github.com/firehol/netdata/releases/download/v1.3.0/netdata-1.3.0.tar.gz
$ tar xzf netdata-1.3.0.tar.gz
$ cd netdata-1.3.0

$ ln -s contrib/debian
$ dpkg-buildpackage -us -uc -rfakeroot
$ ls ../netdata_*.deb

$ cd ..
$ sudo dpkg -i netdata_1.3.0-1_armhf.deb
```