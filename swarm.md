```
GOPATH=/tmp/go go get -d github.com/docker/swarm
GOPATH=/tmp/go GOOS=linux GOARCH=arm GOARM=6 go build --ldflags '-s -extldflags "-static"' -o swarm-1.0.0-armv6h github.com/docker/swarm
GOPATH=/tmp/go GOOS=linux GOARCH=arm GOARM=7 go build --ldflags '-s -extldflags "-static"' -o swarm-1.0.0-armv7h github.com/docker/swarm
```