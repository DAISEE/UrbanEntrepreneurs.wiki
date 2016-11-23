CitizenWatt est un capteur opensource aussi bien sur la partie software et hardware, dont les sources sont disponibles sur Github.  
Celles-ci ont été légérement adaptés pour une installation sur la carte PINE64+.  

# Sources

Dépôts GitHub :  
Base PINE64+ : https://github.com/DAISEE/CitizenWatt-Base  
Sketch Arduino Uno : https://github.com/DAISEE/CitizenWatt-ArduinoBase  
  
Le programme **receive.cpp** a été remplacé par un programme en Python suite à l'ajout de l'Arduino comme intermédiaire.  
  
# Installation  
  
L'installation des packages et librairies indiqués dans les scripts sh est effectuée de façon manuelle (dans l'attente d'une éventuelle automatisation).  

* Copie des sources : déplacer les sources dans /opt/citizenwatt   

* Installation de Python 3.4  

  
    $ aptitude install python3 gcc python3-pip python3-dev  
  

* Installation des packages nécessaires  

    $ aptitude install postgresql supervisor avahi-daemon redis-server iptables-persistent
    $ aptitude install postgresql-server-dev-all
    

* Installation des modules Python

    $ sudo pip3 install requests sqlalchemy pycrypto numpy cherrypy psycopg2 redis

* Création du user citizenwatt sous Debian

    $ sudo adduser citizenwatt

> Mot de passe : citizenwatt

* Création de la base de données

    $ sudo -u postgres psql
    [sudo] password for debian: 
    psql (9.4.9)
    Type "help" for help.

    postgres=# CREATE DATABASE citizenwatt;
    postgres-# CREATE USER citizenwatt PASSWORD 'citizenwatt';
    postgres-# GRANT ALL ON DATABASE citizenwatt TO citizenwatt;
    postgres-# exit
    postgres-# 

* Paramétrage du pare-feu

    iptables -t nat -A PREROUTING -p tcp --dport 80 -j DNAT --to-destination :8080
    /etc/init.d/iptables-persistent save

* Modification des hostname et hosts
Remplacement de "pine64" par "citizenwatt" dans les fichiers /etc/hostname et /etc/hosts

* Copie du fichier de configuration pour le superviseur

    debian@citizenwatt:/opt/citizenwatt$ mv supervisor_citizenwatt.conf /etc/supervisor/conf.d/supervisor_citizenwatt.conf

> _Dans la version actuelle, suite à de pb de lancement au démarrage, cf. issue #3  sur Github, les programmes receive.py et process.py sont lancement manuellement. Ils sont donc commentés dans la config._


