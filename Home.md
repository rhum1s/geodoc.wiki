sudo apt-get install default-jdk

# Installation Oracle JRE 8
Ajout du dépot Oracle
sudo add-apt-repository ppa:webupd8team/java
sudo apt-get update
sudo apt-get install oracle-java8-set-default
java -version
javac -version