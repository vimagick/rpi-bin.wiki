```
wget https://github.com/coreos/flannel/archive/v0.5.5.tar.gz
tar xzf v0.5.5.tar.gz
cd flannel-0.5.5
vi build
# -go build -o ${GOBIN}/flanneld ${REPO_PATH}
# +go build -ldflags "-s -extldflags -static" -o ${GOBIN}/flanneld ${REPO_PATH}
GOARM=6 ./build
mv ./bin/flanneld{,-0.5.5-armv6h}
GOARM=7 ./build
mv ./bin/flanneld{,-0.5.5-armv7h}
```