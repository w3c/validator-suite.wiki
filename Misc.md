## export/import database for local testing

### export (on `hosey.w3.org`)

``` bash
cd /tmp
rm -Rf dump*
mongodump --db vs --out /tmp/dump/
tar cvzf dump.tgz dump/
```

One-liner (from `/tmp`)

``` bash
rm -Rf dump* && mongodump --db vs --out /tmp/dump/ && tar cvzf dump.tgz dump/
```

### import (local)

``` bash
cd /tmp
scp validator@hosey:/tmp/dump.tgz /tmp/
tar xvzf dump.tgz
mongorestore --drop /tmp/dump/vs/ --db "vs-test"
```

One-liner (from `/tmp`)

``` bash
scp validator@hosey:/tmp/dump.tgz /tmp/ && tar xvzf dump.tgz && mongorestore --drop /tmp/dump/vs/ --db "vs-test"
```

### access the logs

``` bash
ssh validator@hosey.w3.org
grep http://www.parl.gc.ca validator-suite-prod/logs/application.log | grep validator_nu | wc -l
```

## how to know all the URLs that were considered (even those from the css-validator)

1. Activate the DEBUG log levels in `application-logger.xml`

``` xml
  <logger name="org.w3.vs.actor.JobActor" level="DEBUG" />  
  <logger name="org.w3.vs.http.Cache" level="DEBUG" />
```

2. save the logs

3. use the following filter in bash

```
cat logs.txt | egrep 'Cache|JobActor' | egrep -o 'http.*$' | awk '!x[$0]++'
```