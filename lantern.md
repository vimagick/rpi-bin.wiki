```
git clone https://github.com/getlantern/lantern.git
cd lantern

VERSION=2.1.1 HEADLESS=1 make docker-linux-arm
mv lantern_linux_arm lantern-2.1.1-armv7h

sed -i 's/GOARM=7/GOARM=6/' Makefile

VERSION=2.1.1 HEADLESS=1 make docker-linux-arm
mv lantern_linux_arm lantern-2.1.1-armv6h
```