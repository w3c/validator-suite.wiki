## export/import database for local testing

### export

``` bash
cd /tmp
rm -Rf dump*
mongodump --db vs --out /tmp/dump/
tar cvzf dump.tgz dump/
```

One-liner

``` bash
validator@hosey:/tmp$ rm -Rf dump* && mongodump --db vs --out /tmp/dump/ && tar cvzf dump.tgz dump/
```

### import

``` bash
cd /tmp
scp validator@hosey:/tmp/dump.tgz /tmp/
tar xvzf dump.tgz ^C
mongorestore --drop /tmp/dump/vs/ --db "vs-test"
```

One-liner

``` bash
betehess@tightlips:/tmp$ scp validator@hosey:/tmp/dump.tgz /tmp/ && tar xvzf dump.tgz && mongorestore --drop /tmp/dump/vs/ --db "vs-test"
```
