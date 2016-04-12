```
mkdir -p ~/go/src/github.com/docker/swarm/
cd ~/go/src/github.com/docker/swarm/
wget -qO- https://github.com/docker/swarm/archive/v1.1.3.tar.gz | tar xz --strip 1
GOPATH=~/go/src/github.com/docker/swarm/Godeps/_workspace:~/go CGO_ENABLED=0 GOOS=linux GOARCH=arm GOARM=6 go build -v -a -tags netgo -installsuffix netgo -ldflags "-s -w -X github.com/docker/swarm/version.GITCOMMIT=1.1.3" -o swarm-1.1.3-armv6h
!!:gs/6/7/
```

----

```
$ docker-swarm create
cddc4d08cc5f9bb9d00b29d76ea26955

$ docker-machine create -d generic --generic-ip-address 192.168.1.154 --generic-ssh-user root --generic-ssh-key ~/.ssh/id_rsa --swarm --swarm-master --swarm-discovery token://cddc4d08cc5f9bb9d00b29d76ea26955 --swarm-image easypi/swarm-arm pi-master

$ docker-machine ls

$ eval $(docker-machine env vultr)

$ docker info
```