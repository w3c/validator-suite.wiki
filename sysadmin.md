## valid.w3.org

* just an nginx proxy on 443 for beta and SNAPSHOT instances
* configured with *.w3.org certificates
* configuration at `/etc/nginx/nginx.conf` and `/etc/nginx/sites-enabled/default`
* largely based on https://github.com/playframework/Play20/wiki/HTTPServer

## hosey.w3.org

* pretty good machine that runs the actual VS instances: `beta` and `SNAPSHOT`
* connect as user `validator`
* instances are expected to live under the `screen` named `validator`
* you need to export your SSH key to pull from the repository (can't do that under `screen`)
* also runs nginx for the local SNAPSHOT instance (443 → 8080)

### some conventions

If you ever make a mistake (like closing a window), please make sure to follow this convention:
* you name the windows based on what's running in them
* `SNAPSHOT` runs the instance in `~/validator-suite-SNAPSHOT/`
* `prod` runs the instance in `~/validator-suite-prod/`
* `SNAPSHOT` runs in dev mode
* `prod` runs in production mode
* don't `killall java`. Whenever possible, try to understand what's going on and use a proper shutdown
* don't modify code locally on servers, or at least don't let pending modifications in place

### screen - survival guide

* `$ screen -x validator` → connect to screen `validator`
* `$ screen -S validator` → create screen named `validator`
* `ctrl-a c` → create new window 
* `ctrl-a n` → navigate to next window
* `ctrl-a p` → navigate to previous window
* `ctrl-a d` → detach from screen
* `ctrl-a A` → rename current window name

## SNAPSHOT instance

* https://hosey.w3.org/suite
* on port 8080
* uses default `conf/application.conf`

### update code

```bash
ssh -A validator@hosey.w3.org
cd ~/validator-suite-SNAPSHOT
git pull
```

### run in dev mode

```bash
../Play20-SNAPSHOT/play -Dhttp.port=8080 -Dconfig.file="conf/application.conf" start
```

Alternatively, you can do the following:

```bash
../Play20-SNAPSHOT/play 'run 8080'
```

## production instance

* https://valid.w3.org/suite
* uses `conf/prod.conf`

### update initial data

After real launch, this should be **deprecated** and replaced with code to update existing data.

```bash
../Play20/play -Dconfig.file="conf/prod.conf" 'run-main org.w3.vs.Main'
```

### update code

```bash
ssh -A validator@hosey.w3.org
cd ~/validator-suite-prod
git pull
```

## stage the project

```bash
../Play20/play 'run-main org.w3.vs.Main build-js' # /!\ build javascripts before staging
../Play20/play clean compile stage
```

## start Validator Suite

Use `ctrl-c` to stop the previous instance, then restart

```bash
target/start -Dhttp.port=11000 -Dconfig.file="conf/prod.conf"
```