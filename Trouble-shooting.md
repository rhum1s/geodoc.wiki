# Geoserver ne démare pas dans Tomcat

## FAIL - Application at context path [/geoserver] could not be started

Regarder les logs au lancement de l'app
`
sudo tail -f /opt/tomcat-latest/logs/catalina.out | grep Error
`

http://www.pc-freak.net/blog/fix-fail-application-context-path-applicationname-started-tomcat-manager/

