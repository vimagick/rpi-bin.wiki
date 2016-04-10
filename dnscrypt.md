## Building

```bash
mkdir ~/dnscrypt-proxy

wget https://github.com/jedisct1/libsodium/releases/download/1.0.10/libsodium-1.0.10.tar.gz
tar xzf libsodium-1.0.10.tar.gz
cd libsodium-1.0.10
./configure --prefix=/usr
make
sudo make install
make install DESTDIR=~/dnscrypt-proxy

sudo ldconfig

wget https://github.com/jedisct1/dnscrypt-proxy/releases/download/1.6.1/dnscrypt-proxy-1.6.1.tar.bz2
tar xjf dnscrypt-proxy-1.6.1.tar.bz2
cd dnscrypt-proxy-1.6.1
./configure --prefix=/usr
make
sudo make install
make install DESTDIR=~/dnscrypt-proxy
```

## Packaging

```
$ tree -F ~/dnscrypt-proxy/
~/dnscrypt-proxy/
├── DEBIAN/
│   ├── control
│   ├── postinst*
│   ├── postrm*
│   └── prerm*
├── lib/
│   └── systemd/
│       └── system/
│           └── dnscrypt-proxy.service
└── usr/
    ├── bin/
    │   └── hostip*
    ├── lib/
    │   ├── libsodium.so -> libsodium.so.18.1.0*
    │   ├── libsodium.so.18 -> libsodium.so.18.1.0*
    │   └── libsodium.so.18.1.0*
    ├── sbin/
    │   └── dnscrypt-proxy*
    └── share/
        ├── dnscrypt-proxy/
        │   ├── dnscrypt-resolvers.csv
        │   └── minisign.pub
        └── man/
            └── man8/
                ├── dnscrypt-proxy.8
                └── hostip.8

$ dpkg -b dnscrypt-proxy dnscrypt-proxy_1.6.1-1_armhf.deb
$ dpkg -i dnscrypt-proxy_1.6.1-1_armhf.deb
```

File: control

```
Package: dnscrypt-proxy
Version: 1.6.1-1
Maintainer: noreply@datageek.info
Depends:
Homepage: https://dnscrypt.org/
Architecture: armhf
Priority: optional
Section: net
Description: A tool for securing communications between a client and a DNS resolver
```

File: postinst

```
#!/bin/bash

ldconfig
systemctl start dnscrypt-proxy
systemctl enable dnscrypt-proxy
```

File: prerm

```
#!/bin/bash

systemctl disable dnscrypt-proxy
systemctl stop dnscrypt-proxy
```

File: postrm

```
#!/bin/bash

ldconfig
```

File: dnscrypt-proxy.service

```
[Unit]
Description=DNSCrypt client proxy
Documentation=man:dnscrypt-proxy(8)
After=network.target
Before=nss-lookup.target

[Service]
Type=simple
NonBlocking=true
ExecStart=/usr/sbin/dnscrypt-proxy \
          -a 0.0.0.0:53 \
          -R cisco

[Install]
WantedBy=multi-user.target
```