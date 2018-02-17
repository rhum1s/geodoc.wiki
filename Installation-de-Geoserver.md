# Didacticiel d'installation testé avec Geoserver 2.12.2, Java Oracle JRE 8 et Tomcat 9

## Ressources utiles
[Extensions Geoserver](http://docs.geoserver.org/latest/en/user/extensions/index.html#extensions)
[Community Modules Geoserver](http://docs.geoserver.org/latest/en/user/community/index.html#community)

## Installation de Java (Oracle JRE 8)
```bash
sudo add-apt-repository ppa:webupd8team/java
sudo apt-get update
sudo apt-get install oracle-java8-set-default
java -version
javac -version
```

## Installation de tomcat9
**For security reasons it is not recommended to run Tomcat as user root**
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
Environment=JAVA_HOME=/usr/lib/jvm/java-8-oracle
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

**MEMO Gestion du serveur**
 1922  sudo systemctl stop tomcat
 1923  sudo systemctl start tomcat
 1928  sudo systemctl stop tomcat
 1939  sudo systemctl start tomcat
 1941  sudo systemctl status tomcat
**|||**

Configuration minimale 
```bash
sudo vi /opt/tomcat-latest/conf/tomcat-users.xml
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

Aller sur [http://localhost:8080/](http://localhost:8080/)

**Les processus java tomcat9 seront visibles sous htop par l'utilisateur tomcat9**

Permettre à connexion au manager à partir de nimporte quel hote

** ||||||||||||||||||||||||||||||||||||||||||||||||| ** 
ATTENTION PEUT ETRE PAS A FAIRE FAIRE P2 AVANT ET TESTER
```
sudo vi /opt/tomcat-latest/conf/manager.xml
```
```
<Context privileged="true" antiResourceLocking="false" 
         docBase="/opt/tomcat-latest/webapps/manager">
    <Valve className="org.apache.catalina.valves.RemoteAddrValve" allow="^.*$" />
</Context>
```
** ||||||||||||||||||||||||||||||||||||||||||||||||| **

Editer les deux fichiers ci-dessous et commenter le code de cette maniere 

```sudo vi /opt/tomcat-latest/webapps/manager/META-INF/context.xml``` ```sudo vi /opt/tomcat-latest/webapps/host-manager/META-INF/context.xml```

```
<Context antiResourceLocking="false" privileged="true" >
    <!--
    <Valve className="org.apache.catalina.valves.RemoteAddrValve"
         allow="127\.\d+\.\d+\.\d+|::1|0:0:0:0:0:0:0:1" />
    -->
</Context>
```
Redémarrer
sudo systemctl restart tomcat

Il est maintenant possible de se connecter au maager de tomcat depuis nimporte quel client

## Déploiement de geoserver (WebARchive)
Télécharger puis décompresser l'archive et déplacer le dossier .war dans les webappp tomcat9
```bash
unzip geoserver-2.12.2-war.zip
sudo mv geoserver.war /opt/tomcat-latest/webapps/
```

Apres quelques minutes aller sur [http://localhost:8080/geoserver](http://localhost:8080/geoserver)

## Installation de Java Advanced Imaging (JAI) 

**! Stopper Tomcat!** 

L’API Java Advanced Imaging (JAI) est une bibliothèque de manipulation d’image avancé construit par Sun. GeoServer nécessite que JAI travaille avec des couvertures et les exploite pour la génération de la sortie WMS. Par défaut, GeoServer GeoServer est livré avec la versione pure de Java JAI, mais l’installation de la version native JAI dans votre JDK / JRE augmentera les performances de traitement d’image de façon significative. ([source](http://geoserver.geo-solutions.it/edu/fr/install_run/jai_io_install.html))

Télécharger le JAI [http://data.opengeo.org/suite/jai/](http://data.opengeo.org/suite/jai/) (attention 64 ou 32 bits)
```bash
wget http://data.opengeo.org/suite/jai/jai-***-lib-linux-amd64-jdk.bin
```

Déplacer le fichier dans le dossier contenant le JDK/JRE et l'executer
```bash
mv jai-***-lib-linux-amd64-jdk.bin /usr/lib/jvm/java-8-oracle/
cd /usr/lib/jvm/java-8-oracle/
$ sudo sh jai-1_1_3-lib-linux-i586-jdk.bin
# accept license
$ sudo rm jai-1_1_3-lib-linux-i586-jdk.bin
```

**Il est également possible d'installer OpenGeo JAI Image I/O mais ce n'est pas forcément recommandé. Voir les recommandations JAVA dans la doc Geoserver si besoin**

Once the installation is complete, you may optionally remove the original JAI files from the GeoServer WEB-INF/lib folder:
**! NOTE PAS FAIT MAIS A TESTER SI SOUCIS !**
```bash
jai_core-x.y.z.jar
# jai_imageio-x.y.jar
jai_codec-x.y.z.jar
```
Redémarrer tomcat. Dans la page status de geoserver on doit lire "Native JAI 	true"



## Installation des modules de Geoserver

### Instalation de [importer](http://docs.geoserver.org/latest/en/user/extensions/importer/index.html)

Télécharger l'extension à partir de la page suivante: http://geoserver.org/release/stable/
```bash
sudo mv geoserver-2.12.2-importer-plugin/*.jar /opt/tomcat-latest/webapps/geoserver/WEB-INF/lib/
```
Redémarrer Geoserver et il devrait y avoir un menu import data en dessous de data

Note: Pour se connecter à Oracle ou Microsoft SQL server il faut unstaller des drivers. Voir la [doc](http://docs.geoserver.org/latest/en/user/extensions/importer/formats.html) du module.


### Installation de l'extension [monitor](http://docs.geoserver.org/latest/en/user/extensions/monitoring/installation.html)

Télécharger l'extension et extraire les fichiers comme précédemment dans WEB-INF/lib

```bash
sudo mv *.jar /opt/tomcat-latest/webapps/geoserver/WEB-INF/lib/
```

**Note ! 
The Database Persistence function is packaged as a separate extension. If you plan to use it both the core “monitor” and “monitor-hibernate” extensions must be installed.** 

### Extension [Vector TIles](http://docs.geoserver.org/latest/en/user/extensions/vectortiles/index.html)
Vérifier les formats de sortie cache des couches wfs
```bash
application/json;type=geojson
application/json;type=topojson
application/x-protobuf;type=mapbox-vector
```

### Installer l'extension CSW
### Installer l'extension WPS
### Installer l'extension CSS Syling
### Installer l'extension YSLD Styling
### Installer l'extension Image Pyramid

## Installation des extensions non officielles
### Installer l'extension [Scripting](http://docs.geoserver.org/latest/en/user/community/scripting/installation.html) **Ne semble pas fonctionner**