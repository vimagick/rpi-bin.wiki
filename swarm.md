```
GOPATH=/tmp/go go get -d github.com/docker/swarm
GOPATH=/tmp/go CGO_ENABLED=0 GOOS=linux GOARCH=arm GOARM=6 go build -a -installsuffix cgo -ldflags "-s" -o swarm-1.0.0-armv6h github.com/docker/swarm
```