```
mkdir -p ~/go/src/github.com/docker/swarm/
cd ~/go/src/github.com/docker/swarm/
wget -qO- https://github.com/docker/swarm/archive/v1.0.0.tar.gz | tar xzf v1.0.0.tar.gz --strip 1
GOPATH=~/go/src/github.com/docker/swarm/Godeps/_workspace:~/go CGO_ENABLED=0 GOOS=linux GOARCH=arm GOARM=6 go build -v -a -tags netgo -installsuffix netgo -ldflags "-w -X github.com/docker/swarm/version.GITCOMMIT 1.0.0" -o swarm-1.0.0-armv6h
GOPATH=~/go/src/github.com/docker/swarm/Godeps/_workspace:~/go CGO_ENABLED=0 GOOS=linux GOARCH=arm GOARM=7 go build -v -a -tags netgo -installsuffix netgo -ldflags "-w -X github.com/docker/swarm/version.GITCOMMIT 1.0.0" -o swarm-1.0.0-armv7h
```