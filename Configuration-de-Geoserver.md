Commencer par changer l'utilisateur par defaut (admin geoserver)
en en créant un nouveau appartenant au group admin (dans l'interface)

# Configuration de la JVM Tomcat
POur modifier le paramètre "Memory Usage" dans Géoserver il faut configurer la JVM
Se référer à la doc pour les paramètres http://docs.geoserver.org/latest/en/user/production/container.html#optimize-your-jvm

```bash
sudo vi /opt/tomcat-latest/bin/setenv.sh
'
export CATALINA_OPTS="$CATALINA_OPTS -Xms2048m"
export CATALINA_OPTS="$CATALINA_OPTS -Xmx3072m"
export CATALINA_OPTS="$CATALINA_OPTS -XX:MaxPermSize=256m"

export CATALINA_OPTS="$CATALINA_OPTS -XX:SoftRefLRUPolicyMSPerMB=36000"
export CATALINA_OPTS="$CATALINA_OPTS -XX:+UseParallelGC"
export CATALINA_OPTS="$CATALINA_OPTS --XX:+UseParNewGC"

# Enable the Marlin rasterizer
export CATALINA_OPTS="-Xbootclasspath/a:/opt/tomcat-latest/webapps/geoserver/WEB-INF/lib/marlin-0.7.5-Unsafe.jar"
export CATALINA_OPTS="-Dsun.java2d.renderer=org.marlin.pisces.MarlinRenderingEngine"
'
sudo chown tomcat9:tomcat9 /opt/tomcat-latest/bin/setenv.sh
sudo chmod 775 /opt/tomcat-latest/bin/setenv.sh
# Restart and inspect then log to see the config vars
sudo systemctl restart tomcat ; sudo tail -f /opt/tomcat-latest/logs/catalina.out

```

# Enable CORS


**_____________________________________________________________________**

**_____________________________________________________________________**

Provoque une erreur qui empeche geoserver de se lancer


AUTRE 




<filter>
  <filter-name>CorsFilter</filter-name>
  <filter-class>org.apache.catalina.filters.CorsFilter</filter-class>
</filter>
<filter-mapping>
  <filter-name>CorsFilter</filter-name>
  <url-pattern>/*</url-pattern>
</filter-mapping>
**_____________________________________________________________________**

**_____________________________________________________________________**


Ouvrir le fichier web.xml et décommenter les lignes suivantes puis redémarer.

```bash
sudo vi /opt/tomcat-latest/webapps/geoserver/WEB-INF/web.xml
'
<web-app>
  <filter>
      <filter-name>cross-origin</filter-name>
      <filter-class>org.eclipse.jetty.servlets.CrossOriginFilter</filter-class>
  </filter>
  <filter-mapping>
      <filter-name>cross-origin</filter-name>
      <url-pattern>/*</url-pattern>
  </filter-mapping>
 </web-app>
'
```

# Mémoire géowebCache JAI Maximum Memory
**TODO**
  
  


# Changer le répertoire des données (**Sécurité**)
Dans le fichier web.xml

**TODO: http://docs.geoserver.org/latest/en/user/geowebcache/config.html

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




 
 
|  
|  
|  
|  
|  
|  
|  
|  
|  
|  
|  
|  
|  
|  
|  

   

# TODO
http://docs.geoserver.org/stable/en/user/production/container.html

VOire si faut enable CORS sur la config geoserver http://docs.geoserver.org/stable/en/user/production/container.html

https://gis.stackexchange.com/questions/234968/increase-memory-usage-of-geoserver-2-10

http://geoserver.geo-solutions.it/edu/fr/adv_gsconfig/gsproduction.html

https://gis.stackexchange.com/questions/10428/geoserver-java-out-of-heap-space-how-do-i-increase-it

comprendre les conf tomcat9 

https://tomcat.apache.org/tomcat-9.0-doc/security-howto.html
https://tomcat.apache.org/tomcat-9.0-doc/manager-howto.html
