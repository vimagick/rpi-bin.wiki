```bash
go get github.com/elastic/beats       
cd $GOPATH/src/github.com/elastic/beats/filebeat/
git checkout v6.1.2
GOARCH=arm GOARM=6 go build -o filebeat-6.1.2-armv7h
GOARCH=arm GOARM=7 go build -o filebeat-6.1.2-armv7h
```