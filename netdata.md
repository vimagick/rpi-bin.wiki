- https://github.com/firehol/netdata/wiki/Installation
- https://github.com/vimagick/dockerfiles/blob/master/netdata/arm/Dockerfile
- https://www.archlinux.org/packages/community/x86_64/netdata/

```bash
$ sudo apt-get install -y zlib1g-dev uuid-dev libmnl-dev gcc make git autoconf autoconf-archive autogen automake pkg-config
$ sudo apt-get install -y debhelper dh-autoreconf dh-systemd

$ wget https://github.com/firehol/netdata/releases/download/v1.6.0/netdata-1.6.0.tar.gz
$ tar xzf netdata-1.6.0.tar.gz

$ cd netdata-1.6.0
$ ln -s contrib/debian
$ dpkg-buildpackage -us -uc -rfakeroot
$ ls ../netdata_*.deb
$ cd ..

$ sudo dpkg -i netdata_1.6.0_armhf.deb
$ sudo chown netdata:netdata /var/lib/netdata/registry/
$ sudo systemctl restart netdata

$ curl http://127.0.0.1:19999/netdata.conf | sudo tee /etc/netdata/netdata.conf
$ sudo systemctl restart netdata
```