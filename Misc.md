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

* Activate the DEBUG log levels in `application-logger.xml`

``` xml
  <logger name="org.w3.vs.actor.JobActor" level="DEBUG" />  
  <logger name="org.w3.vs.http.Cache" level="DEBUG" />
```

* save the logs

* use the following filters in bash

``` bash
cat logs.txt | egrep 'Cache|JobActor' | egrep -o 'http.*$' | sort | uniq | awk '{print "\""$0"\",";}'
```

## restoring data from egp3 backups

### from egp3

Documentation at https://www.w3.org/Systems/Boston/BackupPC

```bash
# su -c bash - backuppc
$ export PATH=/usr/share/backuppc/bin:$PATH
BackupPC_tarCreate -h hosey.w3.org -n 132 -s / /var/lib/mongodb | gzip > hosey.132.tar.gz
```

### from local mongodb instance

WARNING: you will screw up your database

```bash
scp root@egp3.w3.org:/u/backuppc/hosey.139.tar.gz /tmp/
sudo /etc/init.d/mongodb stop
cd /var/lib
sudo rm -Rf mongodb/
sudo tar xvzf /tmp/hosey.139.tar.gz
sudo mv var/lib/mongodb/ .
sudo chown -R mongodb:mongodb mongodb
sudo rm -Rf var/
sudo /etc/init.d/mongodb start
# you can change the data from mongodb here
cd /tmp/
rm -Rf dump* && mongodump --db vs-test --out /tmp/dump/ --collection users && tar cvzf dump.tgz dump/
```

### from prod/test mongodb instance

```bash
scp betehess@128.30.55.135:~/tmp/dump.tgz .
tar xvzf dump.tgz && mongorestore --drop /tmp/dump/vs-test/ --db "vs-tmp"
```

### some things you can do with mongodb

```
var vs = db.getSiblingDB('vs')
var vsTest = db.getSiblingDB('vs-test')
var vsTmp = db.getSiblingDB('vs-tmp') 
vsTmp.users.find({}).forEach(function(user){ if (vs.users.find({ _id: user._id }).count() == 0) { printjson(user.email); vs.users.insert(user) } })
```
