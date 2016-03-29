```
wget https://github.com/coreos/etcd/archive/v2.3.0.tar.gz
tar xzf v2.3.0.tar.gz
cd etcd-2.3.0

GOARCH=arm GOOS=linux GOARM=6 ./build
mv bin/etcd bin/etcd-2.3.0-armv6h
mv bin/etcdctl bin/etcdctl-2.3.0-armv6h

GOARCH=arm GOOS=linux GOARM=7 ./build
mv bin/etcd bin/etcd-2.3.0-armv7h
mv bin/etcdctl bin/etcdctl-2.3.0-armv7h
```