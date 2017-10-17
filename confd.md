```bash
go get -d github.com/kelseyhightower/confd
cd $GOPATH/src/github.com/kelseyhightower/confd
git checkout v0.14.0
GOOS=linux GOARCH=arm GOARM=6 go build -installsuffix cgo -ldflags '-s -extld ld -extldflags -static' -a -x -o confd-0.14.0-armv6l
GOOS=linux GOARCH=arm GOARM=7 go build -installsuffix cgo -ldflags '-s -extld ld -extldflags -static' -a -x -o confd-0.14.0-armv7l
```