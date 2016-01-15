```
wget https://github.com/docker/docker/archive/v1.9.1.tar.gz
tar xzf v1.9.1.tar.gz
cd docker-1.9.1

wget https://github.com/umiddelb/armhf/raw/master/Dockerfile.armv7
sed 's/ENV GOARM 7/ENV GOARM 6/' Dockerfile.armv7 > Dockerfile.armv6
diff Dockerfile.armv*

ln -sf Dockerfile.armv7 Dockerfile
make binary
cp ./bundles/latest/binary/docker /usr/local/bin/docker-1.9.1-armv7h
rm -rf bundles

ln -sf Dockerfile.armv6 Dockerfile
make binary
cp ./bundles/latest/binary/docker /usr/local/bin/docker-1.9.1-armv6h
rm -rf bundles

ln -sf /usr/local/bin/docker-1.9.1-armv7h /usr/local/bin/docker
docker version
```