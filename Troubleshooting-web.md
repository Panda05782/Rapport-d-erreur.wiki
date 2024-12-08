# Rapport d'erreur
# Wu Jiale 07/12/2024 1TL2 et 2TM1
## Situation 1
### Identification de l'erreur:
Lorsque le client utilise la commande dig pour être en contact avec blog.woodytoys.lab et www.woodytoys.lab, le client reçoit bien une ou plusieurs réponses des machines. La commande links http://blog.woodytoys.lab et links http://www.woodytoys.lab montre que le client a accès sur la même page html avec un message bienvenue mais sur la page Bienvenue sur blog et Bienvenue sur www.

### Collecte de symptômes:
La commande ps -A montre que les serveurs sont bien activés et la commande netstat montre le les ip locaux sont permits d'être en contact avec la machine mais la commande ........ montre le l'adresse du répertoire pour amener le client vers le bon page html 

### Description du problème:
L'utilisation de la commande ...... montre que le route vers le répertoire pour les deux pages html sont mal configurer

### Proposition de solution:
Un changement du DomainRoot est nécessaire pour que les pages html soient bien en contact vers le bon fichier indexhtml.
Faire un redémarrage ou un reload des services sont demandées après les changement pour la machine prend bien en compte des changement.


## Situation 2
### Identification de l'erreur:
L'utilisation de la commande links http://www.woodytoys.lab montre que la demande du client sur l'URL n'a pas été trouver. A l'aide d'une capture Wireshark, le résultat montre que le client ne peut pas être en contact avec la machine.

### Collecte de symptômes:


### Description du problème:


### Proposition de solution:


