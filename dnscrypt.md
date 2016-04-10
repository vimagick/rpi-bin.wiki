```bash
wget https://github.com/jedisct1/libsodium/releases/download/1.0.10/libsodium-1.0.10.tar.gz
tar xzf libsodium-1.0.10.tar.gz
cd libsodium-1.0.10
./configure --prefix=/usr
make
sudo make install
sudo ldconfig

wget https://github.com/jedisct1/dnscrypt-proxy/releases/download/1.6.1/dnscrypt-proxy-1.6.1.tar.bz2
tar xjf dnscrypt-proxy-1.6.1.tar.bz2
cd dnscrypt-proxy-1.6.1
./configure --prefix=/usr
make
sudo make install
```