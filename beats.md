```bash
go get -d github.com/elastic/beats
cd $GOPATH/src/github.com/elastic/beats
git checkout v6.3.2
GOOS=linux GOARCH=arm GOARM=7 go build -o filebeat-6.3.2-armv7h github.com/elastic/beats/filebeat
GOOS=linux GOARCH=arm GOARM=7 go build -o heartbeat-6.3.2-armv7h github.com/elastic/beats/heartbeat
GOOS=linux GOARCH=arm GOARM=7 go build -o metricbeat-6.3.2-armv7h github.com/elastic/beats/metricbeat
```