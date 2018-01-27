```bash
go get -d github.com/elastic/beats
cd $GOPATH/src/github.com/elastic/beats/filebeat/
git checkout v6.1.2
GOOS=linux GOARCH=arm GOARM=6 go build -o filebeat-6.1.2-armv6h
GOOS=linux GOARCH=arm GOARM=7 go build -o filebeat-6.1.2-armv7h
```