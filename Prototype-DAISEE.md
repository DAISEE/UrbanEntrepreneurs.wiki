L'objectif du prototype est d'avoir le socle minimal pour permettre de échanges d'énergie pair-à-pair entre plusieurs noeuds du réseau à l'échelle micro :  
- collecte et suivi des données de consommations/production des différents noeuds matérialisés par des Raspberry Pi ou des PINE64+ (brique CitizenWatt)   
- déclenchement d'échange d'énergie à partir d'un seuil de déclenchement, en s'appuyant sur un switch    
- exécution d'une transaction sur la Blockchain traçant l'échange d'énergie (brique Ethereum)  

**Schéma du prototype :** 
![schema prototype](https://hackpad-attachments.imgix.net/hackpad.com_d55JBV5B1Vy_p.602889_1472755256932_14215184_10154001154263915_845143439_o.jpg)

Ainsi chaque noeud est représenté par un Raspberry Pi/PINE64+ associé à un Capteur CitizenWatt et à une source de production ou de consommation.  
  
La première version du prototype va consister notamment à :  
- monter les capteurs CitizenWatt et installer l'application associée  
- mettre en place une blockchain privée avec plusieurs noeuds  
- connecter ces 2 briques pour effectuer les échanges d'énergie  

Du fait de quelques limitations matérielles vis à vis de la blockchain, les Raspberry ont été remplacés par de PINE64+ disposant de 2 fois plus de mémoire.  

![blockchain privée](https://hackpad-attachments.imgix.net/hackpad.com_d55JBV5B1Vy_p.602889_1475329628077_14550923_10154081852823915_1324917954_o.jpg)  






