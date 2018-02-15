# geoserver 2.12.2

## Installation de Java (Oracle JRE 8)
Ajout du dépot Oracle
sudo add-apt-repository ppa:webupd8team/java
sudo apt-get update
sudo apt-get install oracle-java8-set-default
java -version
javac -version

## Installation de tomcat7
__For security reasons it is not recommended to run Tomcat as user root__

## Archive geoserver
unzip geoserver-2.12.2-war.zip