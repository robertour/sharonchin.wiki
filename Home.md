# Wordpress installation in ubuntu

https://www.digitalocean.com/community/tutorials/how-to-install-wordpress-with-lamp-on-ubuntu-18-04
https://ubuntu.com/tutorials/install-and-configure-wordpress#3-configure-apache-for-wordpress

# PHP 7 instead of php 5
Install php

https://stackoverflow.com/questions/35988990/how-to-enable-php7-module-in-apache#35990093

First, disable the php5 module:

a2dismod php5.6

then, enable the php7 module:

a2enmod php7.4

Next, reload/restart the Apache service:

service apache2 restart

# Less


1. Install less:

```
npm install less -g
```

2. Install clean-css:


```
npm install -g less-plugin-clean-css
```

3. Back up `css/sharon-bootstrap.min.css`


4. Locate and go the folder with the `bootstrap.less` (`less/bootstrap.less`)


5. Compile and compress less:


```
lessc bootstrap.less --clean-css="--s1 --advanced --compatibility=ie8" ../css/sharon-bootstrap.min.css
```