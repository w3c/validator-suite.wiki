## valid.w3.org (aka vs-frontend.w3.org)

* Virtual server managed by Puppet
* nginx proxy frontend serving https://validator-suite.w3.org
* Uses W3C SSL certificates
* Configuration at `/etc/nginx/nginx.conf` and `/etc/nginx/sites-enabled/validator-suite.w3.org`
* Takes care of redirecting legacy `https://valid.w3.org` uris
* Largely based on https://github.com/playframework/Play20/wiki/HTTPServer

## gunter.w3.org (aka vs-frontend-dev.w3.org)

* Virtual server managed by Puppet
* nginx proxy frontend serving https://validator-suite-dev.w3.org
* Configuration at `/etc/nginx/nginx.conf` and `/etc/nginx/sites-enabled/validator-suite-dev.w3.org`
* Similar to `valid.w3.org` but for developments

## hosey.w3.org (aka vs-backend.w3.org)

* Physical server not yet managed by Puppet (only backups are in the Puppet scope)
* VS backend server that runs the `PROD` VS instance and assertors
* Connect as user `validator`
* Instances are expected to live under the `screen` session named `validator`
* You need to export your SSH key to pull from the repository (can't do that under `screen`)
* Not accessible from the outside, web connections are proxied to that server from the frontend servers
* Runs a nginx server locally for calling the i18n-checker assertor (`/etc/nginx/sites-enabled/i18n-checker`)

## ernst.w3.org (aka vs-backend-dev.w3.org)

* Physical server managed by Puppet
* VS backend server that runs the `DEV` VS instance and assertors
* Similar to `hosey.w3.org` but for developments

### some conventions

If you ever make a mistake (like closing a window), please make sure to follow this convention:
* you name the screen windows based on what's running in them
* `SNAPSHOT` runs the instance in `~/validator-suite-SNAPSHOT/`
* `PROD` runs the instance in `~/validator-suite-PROD/`
* `SNAPSHOT` runs in dev mode
* `PROD` runs in production mode
* don't `killall java`. Whenever possible, try to understand what's going on and use a proper shutdown
* don't modify code locally on servers, or at least don't let pending modifications in place

### screen - survival guide

* `$ screen -x validator` → connect to screen session `validator`
* `$ screen -S validator` → create screen session named `validator`
* `ctrl-a c` → create new window 
* `ctrl-a n` → navigate to next window
* `ctrl-a p` → navigate to previous window
* `ctrl-a d` → detach from screen
* `ctrl-a A` → rename current window name

## SNAPSHOT instance

* https://validator-suite-dev.w3.org
* runs on `vs-backend-dev.w3.org` on port `9000` (Play default HTTP port)
* uses default `conf/application.conf`

### update code

```bash
ssh -A validator@vs-backend-dev.w3.org
cd ~/validator-suite-SNAPSHOT
git pull
```

### run in dev mode

```bash
~/play/play run
```

## production instance

* https://validator-suite.w3.org
* runs on `vs-backend.w3.org` on port `12000`
* uses `conf/prod.conf`

### update initial data

After real launch, this should be **deprecated** and replaced with code to update existing data.

```bash
../play/play -Dconfig.file="conf/prod.conf" 'run-main org.w3.vs.Main'
```

### update code

```bash
ssh -A validator@vs-backend.w3.org
cd ~/validator-suite-PROD
git pull
```

## stage the project

```bash
../play/play clean compile stage
```

## start Validator Suite

Use `ctrl-c` to stop the previous instance, then restart

```bash
target/start -Dhttp.port=12000 -Dconfig.file="conf/prod.conf"
```