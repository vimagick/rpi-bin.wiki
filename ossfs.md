# Build

```bash
$ git clone https://github.com/aliyun/ossfs.git
$ cd ossfs
$ ./autogen.sh
$ ./configure
$ make install DESTDIR=/tmp/ossfs_install
```

# Package

```bash
$ apt-get install ruby ruby-dev rubygems build-essential
$ gem install --no-ri --no-rdoc fpm
$ fpm -s dir -t deb -n ossfs -v 1.80.1 -C /tmp/ossfs_install -p ossfs_VERSION-1_ARCH.deb -d "fuse >= 2.8.4" -d "libcurl3-gnutls >= 7.0" -d "libxml2 >= 2.6" -d "libssl-dev >= 0.9"
```