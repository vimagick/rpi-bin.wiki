```bash
go get -d github.com/elastic/beats
cd $GOPATH/src/github.com/elastic/beats/filebeat
git checkout v6.2.0
GOOS=linux GOARCH=arm GOARM=7 go build -o filebeat-6.2.0-armv7h
GOOS=linux GOARCH=arm GOARM=6 go build -o filebeat-6.2.0-armv6h
```