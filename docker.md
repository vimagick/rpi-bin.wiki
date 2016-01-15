```
wget https://github.com/docker/docker/archive/v1.9.1.tar.gz
tar xzf v1.9.1.tar.gz
cd docker-1.9.1
wget https://github.com/umiddelb/armhf/raw/master/Dockerfile.armv7
docker build -t docker -f Dockerfile.armv7 .
./bundles/latest/binary/docker version
```