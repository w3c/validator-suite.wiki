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