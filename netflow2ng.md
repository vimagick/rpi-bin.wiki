```bash
sudo apt install -y protoc-gen-go libzmq3-dev
export CGO_ENABLED=1
go mod download
OUTPUT_NAME=dist/netflow2ng make
strip dist/netflow2ng
file dist/netflow2ng
mv dist/netflow2ng /usr/local/bin/
netflow2ng --version
```