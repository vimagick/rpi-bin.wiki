```
cd /tmp
wget https://github.com/kelseyhightower/confd/archive/v0.13.0.tar.gz
tar xzf v0.13.0.tar.gz
mkdir -p $GOPATH/src/github.com/kelseyhightower
mv confd-0.13.0 $GOPATH/src/github.com/kelseyhightower/confd
cd $GOPATH/src/github.com/kelseyhightower/confd
GOOS=linux GOARCH=arm GOARM=6 GOPATH=/tmp/confd-0.13.0/vendor:/tmp/confd-0.13.0 go build -installsuffix cgo -ldflags '-s -extld ld -extldflags -static' -a -x -o confd-0.13.0-armv6l .
GOOS=linux GOARCH=arm GOARM=7 GOPATH=/tmp/confd-0.13.0/vendor:/tmp/confd-0.13.0 go build -installsuffix cgo -ldflags '-s -extld ld -extldflags -static' -a -x -o confd-0.13.0-armv7l .
```