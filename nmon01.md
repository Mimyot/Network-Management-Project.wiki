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

***

Then enable the services with:
```
systemctl enable httpd.service
systemctl enable mariadb.service
```

***

Install the following packages as well
```
yum install gcc glibc glibc-common wget gd gd-devel perl postfix
```

***

Now we are going to install nagios core
Switch over to the tmp directory with “cd tmp”
Then install the nagios core to this directory with (it is all one command)
```
wget -O nagioscore.tar.gz https://github.com/NagiosEnterprises/nagioscore/archive/nagios-4.4.2.tar.gz
```

***

After that is completed extract the file with
```
tar xzf nagioscore.tar.gz
```

***

Head back to your home directory with “cd /” as we are going to install unzip with
```
yum install unzip
```

***

After that is done installing run head over to the following directory with:
```
cd /tmp/nagioscore-nagios-4.4.2
```

***

Then to prepare the source code and configure the installer run:
```
./configure
```

***

Then compile the code with
```
make all
```

***

Create a new user called nagios and add apache to the nagios group with
```
make install-groups-users
usermod -a -G nagios apache
```

***

Then finally install the core with
```
make install
```

***

