# current architecture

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

```
ssh -A validator@hosey.w3.org
cd validator-suite-SNAPSHOT
git pull
screen -x validator
```
### some conventions

If you ever make a mistake (like closing a window), please make sure to follow this convention:
* you name the windows based on what's running in them
* `SNAPSHOT` runs the instance in `~/validator-suite-SNAPSHOT/`
* `prod` runs the instance in `~/validator-suite-prod/`
* `SNAPSHOT` runs in dev mode
* `prod` runs in production mode

### screen: survival guide

* ctrl-a c -> create new window 
* ctrl-a n -> navigate to next window
* ctrl-a p -> navigate to previous window
* ctrl-a d -> detach from screen
* ctrl-a A -> rename current window name


## SNAPSHOT instance



* on hosey.w3.org
* expected to be in screen 

hosey.w3.org runs
* a **SNAPSHOT** instance: this is intended for development test
* a **beta** instance: this is 