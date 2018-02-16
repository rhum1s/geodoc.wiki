Commencer par changer l'utilisateur par defaut (admin geoserver)
en en créant un nouveau appartenant au group admin (dans l'interface)

# Configuration de la JVM Tomcat
## Ressources
https://crunchify.com/how-to-change-jvm-heap-setting-xms-xmx-of-tomcat/

```bash
sudo vi /opt/tomcat-latest/bin/setenv.sh
'
# Donner de la mémoire. Multiples de 1024 pour Xmx. Se référer à la doc pour description variables
xport CATALINA_OPTS="$CATALINA_OPTS -Xms2048m"
export CATALINA_OPTS="$CATALINA_OPTS -Xmx6144m"
export CATALINA_OPTS="$CATALINA_OPTS -XX:MaxPermSize=256m"
'
sudo chown tomcat9:tomcat9 /opt/tomcat-latest/bin/setenv.sh
sudo chmod 775 /opt/tomcat-latest/bin/setenv.sh
# Restart and inspect then log to see the config vars
sudo systemctl restart tomcat ; sudo tail -f /opt/tomcat-latest/logs/catalina.out


```






 
 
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
