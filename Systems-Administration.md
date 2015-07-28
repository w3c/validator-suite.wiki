## Frontend (aka vs-frontend.example.com)

* nginx proxy frontend serving https://validator-suite.example.com
* Uses SSL certificates
* Configuration at `/etc/nginx/nginx.conf` and `/etc/nginx/sites-enabled/validator-suite`
* Based on https://github.com/playframework/Play20/wiki/HTTPServer

## Backend (aka vs-backend.example.com)

* VS backend server that runs the `PROD` VS instance and assertors
* Connect as unprivileged user `validator`
* Instances are expected to live under the `screen` session named `validator`
* Not accessible from the outside, web connections are proxied to that server from the frontend server
* Runs a nginx server locally for calling the i18n-checker assertor, see: https://github.com/w3c/validator-suite/wiki/I18n-checker

## Some conventions

If you ever make a mistake (like closing a window), please make sure to follow this convention:
* Name the screen windows based on what's running in them
* `SNAPSHOT` runs the instance in `~/validator-suite-SNAPSHOT/`
* `PROD` runs the instance in `~/validator-suite-PROD/`
* `SNAPSHOT` runs in dev mode
* `PROD` runs in production mode
* Don't `killall java`. Whenever possible, try to understand what's going on and use a proper shutdown (`ctrl-c`)
* Don't modify code locally on servers, or at least don't let pending modifications in place

screen - survival guide:
* `$ screen -x validator` → connect to screen session `validator`
* `$ screen -S validator` → create screen session named `validator`
* `ctrl-a c` → create new window
* `ctrl-a n` → navigate to next window
* `ctrl-a p` → navigate to previous window
* `ctrl-a d` → detach from screen
* `ctrl-a A` → rename current window name

## SNAPSHOT instance

* https://validator-suite-dev.example.com
* Runs on `vs-backend-dev.example.com` on port `9000` (Play default HTTP port)
* Uses default `conf/application.conf`

### Update code

```bash
ssh validator@vs-backend-dev.example.com
cd ~/validator-suite-SNAPSHOT
git pull
```

### Reset database with default data

Resets the whole database and creates the default users.

```bash
../play/play 'run-main org.w3.vs.Main default'
```

### Run in dev mode

```bash
~/play/play run
```

## PRODUCTION instance

* https://validator-suite.example.com
* Runs on `vs-backend.example.com` on port `9000` (Play default HTTP port)
* Uses `conf/prod.conf`

### Update code

```bash
ssh validator@vs-backend.w3.org
cd ~/validator-suite-PROD
git pull
```

## Stage the project

```bash
../play/play clean compile stage
```

## Start Validator Suite

Use `ctrl-c` to stop the previous instance, then restart

```bash
target/universal/stage/bin/validator-suite -Dconfig.file="conf/prod.conf"
```