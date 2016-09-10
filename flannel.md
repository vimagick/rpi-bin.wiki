```bash
wget https://github.com/coreos/flannel/archive/v0.6.1.tar.gz
tar xzf v0.6.1.tar.gz
cd flannel-0.6.1
vi build
# -go build -o ${GOBIN}/flanneld ${REPO_PATH}
# +go build -ldflags "-s -extldflags -static" -o ${GOBIN}/flanneld ${REPO_PATH}
GOARM=6 ./build
mv ./bin/flanneld{,-0.6.1-armv6h}
GOARM=7 ./build
mv ./bin/flanneld{,-0.6.1-armv7h}
```