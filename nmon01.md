# Setting up Nagios Core on nmon01
In order to run nagios core on you system you must first run this command to install mariadb, php and apache
```
yum install httpd mariadb-server php php-mysql
```

***

To have a secure mariadb installation run this command after the installations are done
```
mysql_secure_installation
```