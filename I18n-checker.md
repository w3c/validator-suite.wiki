## ngninx+fastcgi

### install

``` bash
apt-get install nginx php5-cgi php5-intl php5-curl
hg clone https://dvcs.w3.org/hg/i18n-checker/
cd PATH_TO_VALIDATOR_SUITE
cp conf/i18n-checker/i18-checker.conf /etc/nginx/sites-available/i18n-checker.conf
ln -s /etc/nginx/sites-available/i18n-checker.conf /etc/nginx/sites-enabled/
cp conf/i18n-checker/php-fcgi /etc/init.d/php-fcgi
service php-fcgi restart
service nginx restart
```

### test

``` bash
GET 'http://localhost:11010/check.php?uri=http%3A%2F%2Fwww.w3.org&format=xml'
```

### documentation

* http://nginxlibrary.com/php-fastcgi/

## Quercus-related stuff

* http://old.nabble.com/php.ini-and-include_path-to29537692.html#a29575291
* http://javadoc4.caucho.com/com/caucho/quercus/servlet/QuercusServlet.html
* http://wiki.caucho.com/Quercus:_Tomcat
* http://maillist.caucho.com/pipermail/resin-interest/2010-August/005035.html
* https://blogs.oracle.com/arungupta/entry/php_in_glassfish_using_caucho