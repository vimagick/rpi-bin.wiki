<https://www.archlinux.org/packages/community/x86_64/netdata/>

```
$ sudo apt-get install -y zlib1g-dev uuid-dev libmnl-dev gcc make git autoconf autogen automake pkg-config

$ wget https://github.com/firehol/netdata/releases/download/v1.3.0/netdata-1.3.0.tar.gz
$ tar xzf netdata-1.3.0.tar.gz
$ cd netdata-1.3.0

$ mkdir -p ~/netdata/{DEBIAN,lib/systemd/system}/

$ ./autogen.sh
$ ./configure \
	--prefix="/usr" \
	--sbindir="/usr/sbin" \
	--sysconfdir="/etc" \
	--libexecdir="/usr/lib" \
	--localstatedir="/var" \
	--with-zlib --with-math --with-user=netdata
$ make
$ make DESTDIR=~/netdata install
$ touch ~/netdata/etc/netdata/netdata.conf
$ install -Dm0644 system/netdata.service ~/netdata/lib/systemd/system/netdata.service

$ cd ~
$ tree -F -L 3 netdata
netdata
├── DEBIAN/
│   ├── control
│   └── postinst*
├── etc/
│   └── netdata/
│       ├── apps_groups.conf
│       ├── charts.d.conf
│       └── netdata.conf
├── lib/
│   └── systemd/
│       └── system/
├── usr/
│   ├── libexec/
│   │   └── netdata/
│   ├── sbin/
│   │   └── netdata*
│   └── share/
│       └── netdata/
└── var/
    ├── lib/
    └── log/

$ sudo chown -R root:root netdata
$ dpkg -b netdata netdata_1.3.0-1_armhf.deb
```

File: control

```
Package: netdata
Version: 1.3.0-1
Maintainer: noreply@easypi.info
Homepage: http://my-netdata.io
Architecture: armhf
Priority: extra
Section: utils
Description: Real-time performance monitoring, done right!
```

File: postinst

```
#!/bin/bash

chown_netdata() {
	chown -R netdata:netdata /var/log/netdata
	chown -R netdata:netdata /var/cache/netdata
	chown -R netdata:netdata /usr/share/netdata/web
	chown -R netdata:netdata /etc/netdata
}

post_install() {
	getent group netdata > /dev/null || groupadd -g 134 netdata 1>/dev/null
	getent passwd netdata > /dev/null || useradd -u 134 -d /var/cache/netdata -g netdata -s /bin/nologin netdata 1>/dev/null

	chown_netdata

	echo
	echo "After the daemon has been started for the first time,"
	echo "download the default config file from"
	echo "http://127.0.0.1:19999/netdata.conf"
	echo
	echo "Copy it to /etc/netdata/ and modify it."
	echo
}

post_upgrade() {
	chown_netdata
}

post_install
```