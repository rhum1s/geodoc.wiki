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

# Enable CORS côté geoserver
**Attention - La modification proposée par défaut peut faire planter géoserver et l'empecher de démarrer. La configuration directement ci-dessous est à préférer à la numéro 2.**

Ouvrir le fichier /opt/tomcat-latest/webapps/geoserver/WEB-INF/web.xml et ajouter le code suivant dans la partie mantionant '*cross*'
```bash
<filter>
  <filter-name>CorsFilter</filter-name>
  <filter-class>org.apache.catalina.filters.CorsFilter</filter-class>
</filter>
<filter-mapping>
  <filter-name>CorsFilter</filter-name>
  <url-pattern>/*</url-pattern>
</filter-mapping>

'
Solutiuon 2 - Si la solution 1 n'a pas fonctionnée:
Dans le même fichier décommenter les lignes suivantes (en ayant supprimé le code de la solutionn 1)

  <filter>
      <filter-name>cross-origin</filter-name>
      <filter-class>org.eclipse.jetty.servlets.CrossOriginFilter</filter-class>
  </filter>
  ...
  <filter-mapping>
      <filter-name>cross-origin</filter-name>
      <url-pattern>/*</url-pattern>
  </filter-mapping>
'
```


# Enable CORS côté tomcat
**FAIT MAIS PEUT ETRE PAS NECESSAIRE A TESTER EN SUPPRIMANT CETTE MODIF**

`sudo vi /opt/tomcat-latest/conf/web.xml`

```xml
     <!-- ================== Built In Filter Definitions ===================== -->

      ...

     <filter>
       <filter-name>CorsFilter</filter-name>
       <filter-class>org.apache.catalina.filters.CorsFilter</filter-class>
     </filter>
     <filter-mapping>
       <filter-name>CorsFilter</filter-name>
       <url-pattern>/*</url-pattern>
     </filter-mapping>

    <!-- ==================== Built In Filter Mappings ====================== -->
``` 
**Be aware, though, that Firefox does not like Access-Control-Allow-Origin: * and requests with credentials (cookies): when responding to a credentialed request, server must specify a domain, and cannot use wild carding.**

# Test CORS 

Pour tester un flux WFS geoserver en GeoJson:
```
http://192.168.205.130:8080/geoserver/wfs?service=wfs&version=2.0.0&request=GetFeature&typeNames=tiger:poly_landmarks&outputFormat=application%2Fjson
```

Pour tester à partir d'un client leaflet lancer le script suivant sur un serveur web local, distant, ...
```php
<html>
<head>
  <title>Test WFS CORS</title>
    <link rel="stylesheet" href="https://unpkg.com/leaflet@1.3.1/dist/leaflet.css"
      integrity="sha512-Rksm5RenBEKSKFjgI3a41vrjkw4EVPlJ3+OiI65vTjIdo9brlAacEuKOiQ5OFh7cOI1bkDwLqdLw3Zg0cRJAAQ=="
      crossorigin=""/>
    <script src="https://unpkg.com/leaflet@1.3.1/dist/leaflet.js"
      integrity="sha512-/Nsx9X4HebavoBvEBuyp3I7od5tA0UzAxs+j83KgC8PU0kgB4XiK4Lfe4y4cgBtaRJQEIFCW+oC506aPT2L1zw=="
      crossorigin=""></script>
    <script src="http://code.jquery.com/jquery-3.3.1.min.js"
      integrity="sha256-FgpCb/KJQlLNfOu91ta32o/NMZxltwRo8QtmkMRdAu8="
      crossorigin="anonymous"></script>
  <style>#map{ height: 100% }</style>

</head>
<body>
  <div id="map"></div>
  <script>
    var wfs_address = "http://localhost:8080/geoserver/wfs?service=wfs&version=2.0.0";
  
  // initialize the map
  var map = L.map('map').setView([40.771133, -73.974187], 12);
    var urlbasemap = 'https://{s}.tiles.mapbox.com/v3/aj.map-zfwsdp9f/{z}/{x}/{y}.png'; // AJ Ashton's Terrain Grey
    var attrib = '&copy; Mapbox';
    L.tileLayer(urlbasemap, {
            name: "fond",
            attribution: attrib,
            opacity: 0.75
    }).addTo(map);

function create_wfs_layer(){   
    
    $.ajax({
        url: wfs_address + "&request=GetFeature&typeNames=tiger:poly_landmarks&outputFormat=application%2Fjson",
        datatype: 'json',
        jsonCallback: 'getJson',
        success: function (data) {
            layer = L.geoJSON(data, {
                name: 'nom',                
            });     
            layer.addTo(map);
            
        },
    });    
};
create_wfs_layer();

  </script>
</body>
</html>
```

Lancer le script sur un client local, distant, ...



















# Mémoire géowebCache JAI Maximum Memory
**TODO**
  
  


# Changer le répertoire des données (**Sécurité**)

`/webapps/geoserver/data`

Pour pouvoir faire plus facilement les updates de geoserver, il faut avoir les données et les conf en dehors de l'alication principale. 

```bash
# Déplacer le dossier et son contenu puis le renommer
sudo mv /opt/tomcat-latest/webapps/geoserver/data /
sudo mv /data /geoserver

# Affecter les droits à tomcat
sudo chown -R tomcat9:tomcat9 /geoserver
sudo chmod 775 -R /geoserver
```
ajouter le code suivant au fichier `sudo vi /opt/tomcat-latest/webapps/geoserver/WEB-INF/web.xml`
```xml
  <context-param>
    <param-name>GEOSERVER_DATA_DIR</param-name>
    <param-value>/geoserver</param-value>
  </context-param>
```
Rédémarer tomcat










# Configurer GéoWebCache
**TODO:** http://docs.geoserver.org/latest/en/user/geowebcache/config.html
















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
