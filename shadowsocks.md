## Binary

- OpenWrt: https://dl.bintray.com/aa65535/opkg/
- Debian: https://github.com/EasyPi/docker-shadowsocks-libev/releases

## Build

```
sudo apt-get install -y build-essential \
                        autoconf \
                        libtool \
                        libssl-dev \
                        gawk \
                        debhelper \
                        dh-systemd \
                        init-system-helpers \
                        pkg-config
wget https://github.com/shadowsocks/shadowsocks-libev/archive/v2.4.7.tar.gz
tar xzf v2.4.7.tar.gz
cd shadowsocks-libev-2.4.7
dpkg-buildpackage -b -us -uc -i
```