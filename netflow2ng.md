```bash
sudo apt install -y protoc-gen-go libzmq3-dev
export CGO_ENABLED=1
mkdir netflow2ng
cd netflow2ng
curl -sSfL https://github.com/synfinatic/netflow2ng/archive/refs/tags/v0.2.2.tar.gz | tar xz --strip 1
go mod download
OUTPUT_NAME=dist/netflow2ng make
strip dist/netflow2ng
file dist/netflow2ng
mv dist/netflow2ng /usr/local/bin/
netflow2ng --version
```