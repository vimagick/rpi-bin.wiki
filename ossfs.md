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
$ fpm -s dir -t deb -n ossfs -v 1.80.1 -a armhf -C /tmp/ossfs_install -p ossfs_VERSION-1_ARCH.deb -d "fuse >= 2.8.4" -d "libcurl3-gnutls >= 7.0" -d "libxml2 >= 2.6" -d "libssl1.0.0 >= 1.0.1"
```

## Passwd

```
# /etc/passwd-ossfs
Bucket_Name:Access_Key_ID:Access_Key_Secret
```

## Default

```ini
# /etc/default/ossfs
ENDPOINT=https://oss-cn-shanghai.aliyuncs.com
BUCKET=webcam
TARGET=/mnt/oss
EXTRA_OPTS="-o allow_other"
```

## Systemd

```ini
# /etc/systemd/system/ossfs.service
[Unit]
Description=Mount Aliyun OSS Bucket
After=network.target

[Service]
Type=oneshot
EnvironmentFile=/etc/default/ossfs
ExecStartPre=/bin/mkdir -p ${TARGET}
ExecStart=/usr/local/bin/ossfs ${BUCKET} ${TARGET} -o url=${ENDPOINT} $EXTRA_OPTS
ExecStop=/bin/fusermount -u ${TARGET}
RemainAfterExit=yes

[Install]
WantedBy=multi-user.target
```