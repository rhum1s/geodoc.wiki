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

Enable CORS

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
