Optional Software installation on Ubuntu 18.04
====================

## Install MySQL: ##

Install MySQL:

```
sudo apt update
sudo apt install mysql-server
```

Setup MySQL:

```
sudo mysql_secure_installation
```

Create User:

```
sudo mysql -u root -p
CREATE USER 'jasp'@'localhost' IDENTIFIED BY 'jasppP@1';
GRANT ALL PRIVILEGES ON *.* TO 'jasp'@'localhost';
```

## Install GeoServer:

Install Apache2 and apache2 Mods

```
sudo apt update
sudo apt install software-properties-common
sudo apt install apache2 libapache2-mod-wsgi-py3
```

Install GeoServer

```
sudo apt install tomcat8 tomcat8-admin unzip

mkdir ~/geoserver_inst
sudo wget http://sourceforge.net/projects/geoserver/files/GeoServer/2.16.2/geoserver-2.16.2-war.zip -P ~/geoserver_inst/

sudo unzip ~/geoserver_inst/geoserver-2.16.2-war.zip -d ~/geoserver_inst/

sudo mv ~/geoserver_inst/geoserver.war /var/lib/tomcat8/webapps/

sudo a2enmod proxy proxy_ajp
sudo service apache2 restart
sudo service tomcat8 restart
```