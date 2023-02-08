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


After that is completed extract the file with
```
tar xzf nagioscore.tar.gz
```


Head back to your home directory with “cd /” as we are going to install unzip with
```
yum install unzip
```


After that is done installing run head over to the following directory with:
```
cd /tmp/nagioscore-nagios-4.4.2
```


Then to prepare the source code and configure the installer run:
```
./configure
```


Then compile the code with
```
make all
```


Create a new user called nagios and add apache to the nagios group with
```
make install-groups-users
usermod -a -G nagios apache
```


Then finally install the core with
```
make install
```

***

## Core Configuration
These following commands need to be run to install the script to manage the service, add the sample configuration files, add the external command file, and the Apache web server config files
```
make install-daemoninit
make install-config
make install-commandmode
make install-webconf
```

Once these installs are complete head back to the home directory and restart httpd with
```
systemctl restart httpd
```

***

Now we are going to create the nagiosadmin user that we use later to sign into the monitoring system
```
htpasswd -c /usr/local/nagios/etc/htpasswd.users nagiosadmin
```

The following plugins also need to be installed as well with (this is also all one command)
```
yum install gcc glibc glibc-common make gettext automake autoconf wget openssl-devel net-snmp net-snmp-utils epel-release perl-Net-SNMP
```

***

Head back over to the tmp directory where we will extract the plugins using the following command (also all one command)
```
wget --no-check-certificate -O nagios-plugins.tar.gz https://github.com/nagios-plugins/nagios-plugins/archive/release-2.2.1.tar.gz
```

Then extract the files with 
```
tar zxf nagios-plugins.tar.gz
```

After that is completed head over to the plugins directory with 
```
cd /tmp/nagios-plugins-release-2.2.1/
```

Then run the following commands to finish up the installation
```
./tools/setup
./configure
make
make install
```

***

Now that we are all done with installing nagios core onto the system, start the service with 
```
systemctl start nagios
```

__Don’t forget to add port 80 permanently to the firewall__

```
firewall-cmd --add-port=80/tcp –-permanent
firewall-cmd —-reload
```
Head over to a browser on another workstation and head to:
`“http://YOURIP/nagios”`

It will prompt with the login which we set the username to “nagiosadmin” and whatever you set the password to be, once signed in your dashboard will show “localhost” which is nmon01 that we installed the monitoring system onto.

![project1](https://user-images.githubusercontent.com/90065563/217652163-9e866f2a-f81a-470f-891f-7aeb464e6732.png)

![project2](https://user-images.githubusercontent.com/90065563/217652198-39d3e843-0468-4ec2-8c1e-7c3e1a57f0c8.png)


***

# Monitoring mgmt01



***

# Comments on Nagios

Nagios, like all other software, has a list of pros and cons of use. 

We found that the cons consisted of:
* Not beginner-friendly, complex thinking/troubleshooting skills required
* Slow refresh time for things that are being monitored 
* Outdated
* Confusing interface and excruciating configuration at times
* Many features are not available In this free version of Nagios

We found that the pros consisted of:
* Relatively easy to install but can become confusing when adding systems to be monitored
* Lots of options in regard to how you would like to monitor your systems
* Open source and free to use

Overall, we would probably not recommend this software because there are definitely newer and better options out there. 

***
