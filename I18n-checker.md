## ngninx + FastCGI

### Install

```bash
apt-get install mercurial nginx nginx-light php5-fpm php5-intl php5-curl php5-tidy
cd ~validator
hg clone https://dvcs.w3.org/hg/i18n-checker/
chown www-data:validator i18n-checker/logs
cp PATH_TO_VALIDATOR_SUITE/conf/i18n-checker/etc/php5/fpm/pool.d/www.conf /etc/php5/fpm/pool.d/
service php5-fpm restart
cp PATH_TO_VALIDATOR_SUITE/conf/i18n-checker/etc/nginx/sites-available/i18n-checker /etc/nginx/sites-available/
cd /etc/nginx/sites-enabled/
rm default
ln -s ../sites-available/i18n-checker .
mkdir -p /var/log/nginx/w3.org/i18n-checker
service nginx configtest && service nginx restart
```

### Test

PHP-FPM Status page
``` bash
GET 'http://localhost:11010/fpm/status'
```

I18n Checker
``` bash
GET 'http://localhost:11010/check.php?uri=http://www.w3.org&format=xml'
```

### Documentation

* http://wiki.nginx.org/PHPFcgiExample

## Quercus-related stuff

* http://old.nabble.com/php.ini-and-include_path-to29537692.html#a29575291
* http://javadoc4.caucho.com/com/caucho/quercus/servlet/QuercusServlet.html
* http://wiki.caucho.com/Quercus:_Tomcat
* http://maillist.caucho.com/pipermail/resin-interest/2010-August/005035.html
* https://blogs.oracle.com/arungupta/entry/php_in_glassfish_using_caucho