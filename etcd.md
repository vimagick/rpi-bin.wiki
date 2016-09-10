```bash
wget https://github.com/coreos/etcd/archive/v3.0.8.tar.gz
tar xzf v3.0.8.tar.gz

mkdir -p $GOPATH/src/github.com/coreos
mv etcd-3.0.8 $GOPATH/src/github.com/coreos/etcd
cd $GOPATH/src/github.com/coreos/etcd

GOARCH=arm GOOS=linux GOARM=6 ./build
mv bin/etcd bin/etcd-3.0.8-armv6h
mv bin/etcdctl bin/etcdctl-3.0.8-armv6h

GOARCH=arm GOOS=linux GOARM=7 ./build
mv bin/etcd bin/etcd-3.0.8-armv7h
mv bin/etcdctl bin/etcdctl-3.0.8-armv7h
```