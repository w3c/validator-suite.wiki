## export/import database for local testing

### export

Create a backup of the `vs` MongoDB database and compress it

``` bash
cd /tmp
rm -Rf dump*
mongodump --db vs --out /tmp/dump/
tar cvzf dump.tgz dump/
```

### import (local)

Restore an earlier database backup in a new `vs-test` MongoDB database

``` bash
tar xvzf dump.tgz
mongorestore --drop /tmp/dump/vs/ --db "vs-test"
```

## mongodb useful commands

```
var vs = db.getSiblingDB('vs')
var vsTest = db.getSiblingDB('vs-test')
var vsTmp = db.getSiblingDB('vs-tmp') 
vsTmp.users.find({}).forEach(function(user){ if (vs.users.find({ _id: user._id }).count() == 0) { printjson(user.email); vs.users.insert(user) } })
```

## access the logs

The logs are located under `validator-suite-prod/logs/application.log`

``` bash
grep http://example.com/ validator-suite-prod/logs/application.log | grep validator_nu | wc -l
```

### how to know all the URLs that were considered (even those from the css-validator)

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