``` bash
validator@hosey:/tmp$ rm -Rf dump* && mongodump --db vs --out /tmp/dump/ && tar cvzf dump.tgz dump/
```