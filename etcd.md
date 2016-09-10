```bash
wget https://github.com/coreos/etcd/archive/v2.3.7.tar.gz
tar xzf v2.3.7.tar.gz

mkdir -p $GOPATH/src/github.com/coreos
mv etcd-2.3.7 $GOPATH/src/github.com/coreos/etcd
cd $GOPATH/src/github.com/coreos/etcd

GOARCH=arm GOOS=linux GOARM=6 ./build
mv bin/arm/etcd bin/arm/etcd-2.3.7-armv6h
mv bin/arm/etcdctl bin/arm/etcdctl-2.3.7-armv6h

GOARCH=arm GOOS=linux GOARM=7 ./build
mv bin/arm/etcd bin/arm/etcd-2.3.7-armv7h
mv bin/arm/etcdctl bin/arm/etcdctl-2.3.7-armv7h
```

```
bin/
└── arm/
    ├── etcd-2.3.7-armv6h*
    ├── etcd-2.3.7-armv7h*
    ├── etcdctl-2.3.7-armv6h*
    └── etcdctl-2.3.7-armv7h*
```