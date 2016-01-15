```
wget https://github.com/docker/docker/archive/v1.9.1.tar.gz
tar xzf v1.9.1.tar.gz
cd docker-1.9.1

wget https://github.com/umiddelb/armhf/raw/master/Dockerfile.armv7
sed 's/ENV GOARM 7/ENV GOARM 6/' Dockerfile.armv7 > Dockerfile.armv6
diff Dockerfile.armv*

docker build -t docker -f Dockerfile.armv7 .
cp ./bundles/latest/binary/docker /usr/local/bin/docker-1.9.1-armv7h

docker build -t docker -f Dockerfile.armv6 .
cp ./bundles/latest/binary/docker /usr/local/bin/docker-1.9.1-armv6h
```