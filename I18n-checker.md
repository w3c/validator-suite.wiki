## Nginx + FastCGI

How to install the [W3C Internationalization Checker](https://github.com/w3c/i18n-checker) locally to be used as a Validator Suite assertor (see the `application.assertor.i18n-checker.url` [Validator Suite configuration](https://github.com/w3c/validator-suite/blob/master/conf/application.conf) parameter).

### Install

On Debian/Ubuntu based systems.

Commands to run as root user (or using `sudo`)

```bash
apt-get install git nginx nginx-light php5-fpm php5-intl php5-curl php5-tidy
cd ~validator
git clone https://github.com/w3c/i18n-checker
chown www-data:validator i18n-checker/logs

# PHP-FPM
cp PATH_TO_VALIDATOR_SUITE/conf/i18n-checker/etc/php5/fpm/pool.d/www.conf /etc/php5/fpm/pool.d/
vi /etc/nginx/fastcgi_params
# Add the following line to that file:
#  fastcgi_param  SCRIPT_FILENAME    $request_filename;
service php5-fpm restart

# Nginx
cp PATH_TO_VALIDATOR_SUITE/conf/i18n-checker/etc/nginx/sites-available/i18n-checker /etc/nginx/sites-available/
cd /etc/nginx/sites-enabled/
rm default
ln -s /etc/nginx/sites-available/i18n-checker .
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