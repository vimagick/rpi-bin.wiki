```bash
go get -d github.com/adnanh/webhook
CGO_ENABLED=0 GOOS=linux GOARCH=arm GOARM=6 go build -installsuffix cgo -ldflags '-s -extld ld -extldflags -static' -a -x -o webhook-2.3.8-armv6h github.com/adnanh/webhook
CGO_ENABLED=0 GOOS=linux GOARCH=arm GOARM=7 go build -installsuffix cgo -ldflags '-s -extld ld -extldflags -static' -a -x -o webhook-2.3.8-armv7h github.com/adnanh/webhook
```