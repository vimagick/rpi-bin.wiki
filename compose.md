
## AlarmPi

```bash
#!/bin/bash
#
# Build docker-compose binary for ARM on AlarmPi
#

(($(id -u) == 0)) && echo 'cannot run as root' && exit 1

export VIRTUALENVWRAPPER_PYTHON=/usr/bin/python2
. /usr/bin/virtualenvwrapper.sh
mktmpenv
cdsitepackages
 
pip install docker-compose==1.5.2 pyinstaller==3.0
pip install -d . --no-use-wheel --no-deps pyinstaller==3.0
tar xzf PyInstaller-*.tar.gz
cd PyInstaller-*/bootloader
sed -i '/-m32/s/^/#/' wscript
export CFLAGS='-w'
./waf all --no-lsb
cp -r ../PyInstaller/bootloader/Linux-32bit-arm/ ../../PyInstaller/bootloader/
 
cdsitepackages
mkdir bin
curl -sSL https://github.com/docker/compose/raw/master/docker-compose.spec > docker-compose.spec
curl -sSL https://github.com/docker/compose/raw/master/bin/docker-compose > bin/docker-compose
 
pyinstaller docker-compose.spec
cp docker-compose/dist/docker-compose /usr/local/bin/
chmod +x /usr/local/bin/docker-compose
ln -sf /usr/local/bin/{docker-compose,fig}
fig --version
#deactivate
```

## Raspbian

```bash
#!/bin/bash
#
# Build docker-compose binary for ARM on Raspbian
#

(($(id -u) == 0)) && echo 'cannot run as root' && exit 1

export VIRTUALENVWRAPPER_PYTHON=/usr/bin/python2
. /usr/local/bin/virtualenvwrapper.sh
mktmpenv
cdsitepackages
 
pip install docker-compose==1.5.2 pyinstaller==3.0
pip install -d . --no-use-wheel --no-deps pyinstaller==3.0
tar xzf PyInstaller-*.tar.gz
cd PyInstaller-*/bootloader
sed -i '/-m32/s/^/#/' wscript
export CFLAGS='-w'
./waf all --no-lsb
cp -r ../PyInstaller/bootloader/Linux-32bit-arm/ ../../PyInstaller/bootloader/
 
cdsitepackages
mkdir bin
curl -sSL https://github.com/docker/compose/raw/master/docker-compose.spec > docker-compose.spec
curl -sSL https://github.com/docker/compose/raw/master/bin/docker-compose > bin/docker-compose
 
pyinstaller docker-compose.spec
cp dist/docker-compose /usr/local/bin/
chmod +x /usr/local/bin/docker-compose
ln -sf /usr/local/bin/{docker-compose,fig}
fig --version
#deactivate
```

```bash
#!/bin/bash

curl https://bootstrap.pypa.io/get-pip.py | python
pip install virtualenvwrapper
apt install -y build-essential python-dev
chmod 777 /usr/local/bin/
su -l pi
bash -x /tmp/build-docker-compose.sh
```
