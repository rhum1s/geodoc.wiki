# Didacticiel d'installation testé avec Geoserver 2.12.2, Java Oracle JRE 8 et Tomcat 9

## Installation de Java (Oracle JRE 8)
Ajout du dépot Oracle
```bash
sudo add-apt-repository ppa:webupd8team/java
sudo apt-get update
sudo apt-get install oracle-java8-set-default
java -version
javac -version
```

## Installation de tomcat9
__For security reasons it is not recommended to run Tomcat as user root__
```bash
# Create new system user
useradd -r tomcat9 --shell /bin/false
# DL derniere version de Tomcat dans /opt
wget http://***/tomcat-9/v9.0.0.M9/bin/apache-tomcat-9.0.0.M9.tar.gz
# Create a symbolic link of the Tomcat directory to /opt/tomcat-latest and set the appropriate ownership
ln -s apache-tomcat-9.*** tomcat-latest
chown -hR tomcat9: tomcat-latest apache-tomcat-9.***
```
Tomcat can be started, stopped and restarted using the bash scripts located in /opt/tomcat-latest/bin 
Can also create a systemd init file for that purpose
```bash
vi /etc/systemd/system/tomcat.service
```
```bash
[Unit]
Description=Tomcat9
After=network.target

[Service]
Type=forking
User=tomcat9
Group=tomcat9

Environment=CATALINA_PID=/opt/tomcat-latest/tomcat9.pid
Environment=JAVA_HOME=/usr/lib/jvm/java-8-oracle # ORIG: java-1.8.0-openjdk-amd64
Environment=CATALINA_HOME=/opt/tomcat-latest
Environment=CATALINA_BASE=/opt/tomcat-latest
Environment="CATALINA_OPTS=-Xms512m -Xmx512m"
Environment="JAVA_OPTS=-Dfile.encoding=UTF-8 -Dnet.sf.ehcache.skipUpdateCheck=true -XX:+UseConcMarkSweepGC -XX:+CMSClassUnloadingEnabled -XX:+UseParNewGC"

ExecStart=/opt/tomcat-latest/bin/startup.sh
ExecStop=/opt/tomcat-latest/bin/shutdown.sh

[Install]
WantedBy=multi-user.target
```

Reload the systemd daemon, start the Tomcat server and enable it to start on boot
```bash
systemctl daemon-reload
systemctl start tomcat
systemctl enable tomcat
```

Aller sur [http://localhost:8080/](http://localhost:8080/)

Configuration TODO NON VALIDE
```bash
sudo vi /opt/tomcat-latest/conf/tomcat-users
```
```bash
<role rolename="manager-gui"/>
<role rolename="manager-script"/>
<user username="***" password="***" roles="manager-gui, manager-script"/>
```

Si soucis port aller sur 
```bash
sudo vi /opt/tomcat-latest/conf/server.xml
```
```bash
<Connector port="8080" protocol="HTTP/1.1" connectionTimeout="20000" redirectPort="8443" />
```

__Les processus java tomcat9 seront visibles sous htop par l'utilisateur tomcat9__

## Installation de geoserver WebARchive
Télécharger puis décompresser l'archive et déplacer le dossier .war dans les webappp tomcat9
```bash
unzip geoserver-2.12.2-war.zip
sudo mv geoserver.war /opt/tomcat-latest/webapps/
```

Apres quelques minutes aller sur [localhost:8080/geoserver](localhost:8080/geoserver)