## Installation notes

* [Installing Graphite from Source](https://gist.github.com/c83e02b55e0288c72409)
* [additional notes](http://linuxracker.com/2012/03/31/setting-up-graphite-server-on-debian-squeeze/)

## common problems

### Error writing to Graphite: Connection refused

```
[warn] c.y.m.r.GraphiteReporter - Error writing to Graphite: Connection refused
```

* check that port 2003 is opened for TrustedNetwork

```
telnet booberella 2003
```

* check that the server is started

```
booberella:~# /opt/graphite/bin/carbon-cache.py stop
Sending kill signal to pid 2726
No process with pid 2726 running
booberella:~# /opt/graphite/bin/carbon-cache.py start
Removing stale pidfile /opt/graphite/storage/carbon-cache-a.pid
Starting carbon-cache (instance a)
```