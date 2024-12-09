# Rapport d'erreur
# Wu Jiale 10/12/2024 1TL2 et 2TM1
## Situation 1
### Identification de l'erreur:
* Lorsque le client utilise la commande `dig `pour être en contact avec blog.woodytoys.lab et www.woodytoys.lab, le client reçoit bien une ou plusieurs réponses des machines.

![image](https://github.com/user-attachments/assets/0e1a6d18-339d-4650-9cf1-95c8d0be4452)
![image](https://github.com/user-attachments/assets/b4fe535f-6f73-406e-a13f-20ca20a19a05)

* La commande `links http://www.woodytoys.lab` montre que le client accède bien sur la page www mais mais la commande links `http://blog.woodytoys.lab` montre que le client reçoit la page www mais pas la page blog.

![image](https://github.com/user-attachments/assets/9ced6db7-14a0-46ed-a381-2a00763ce3a2)
![image](https://github.com/user-attachments/assets/73c07c72-9e64-4213-a6f0-679895426386)


### Collecte de symptômes:
* L'utilisation du wireshark montre que il n'y a pas eu de problème de connexion et que les machines répondent aux demandes du client. En Cherchant plus en profondeur, le client demande URI avec blog mais reçoit un html WWW

![image](https://github.com/user-attachments/assets/6da2d508-c65d-46eb-b9b8-81e869938ca8)
![image](https://github.com/user-attachments/assets/3bfe4a60-74a4-4f01-8898-428a1d66361e)

* La commande `ps -A` montre que les serveurs sont bien activés et la commande netstat montre les ports sont 80 et 8000. La commande `links http://blog.woodytoys.lab:8000` en précisant le port prouve que le client peut accéder sur le site blog et que le site blog existe bien.

![image](https://github.com/user-attachments/assets/ad635054-836f-4a51-bfe2-ba6ecd7de6d6)
![image](https://github.com/user-attachments/assets/c5f84242-50b2-414c-b427-28ffd95e7023)

### Description du problème:
* La commande `apache2ctl -S` montre la configuration du fichier que la configuration de blog.woodytoys.lab a été configuré sur un port 8000 dans le fichier blog-woodytoys-lab.conf.

![image](https://github.com/user-attachments/assets/b2ab07e1-d4ef-4c4e-9519-9f4882e64917)


### Proposition de solution:
* Dans le fichier blog-woodytoys-lab.conf, changer la ligne <VirtualHost *:8000> en <VirtualHost *:80>.
Faire un redémarrage ou un reload des services sont demandées après les changement pour la machine prend bien en compte des changement.

![image](https://github.com/user-attachments/assets/3fe70742-b291-4e41-a346-85969f817212)


## Situation 2
### Identification de l'erreur:
* L'utilisation de la commande `links http://www.woodytoys.lab` montre que la demande du client sur l'URL n'a pas été trouver et reçoit en retour une erreur404. A l'aide d'une capture Wireshark, la demande à bien été reçu par la machine mais ne trouve pas 

![image](https://github.com/user-attachments/assets/d0463a9c-7ff6-4028-aaf6-e59472147d57)

* A l'aide d'une capture Wireshark, la demande à bien été reçu par la machine mais ne trouve pas

![image](https://github.com/user-attachments/assets/98d984c7-6545-478d-9ba4-c5c2d2eadf6d)

### Collecte de symptômes:
* La commande `dig @192.168.0.2 www.woodytoys.lab` et `dig @192.168.0.2 blog.woodytoys.lab` montre que le problème ne survient pas des machines RESOLVER et SOA

![image](https://github.com/user-attachments/assets/31c48f70-d556-41aa-b286-631ee2c36016)

* Les commandes `netstat -nltpu` et `apache2ctl -S` montrent que l'utilisation du port et la configuration n'a rien de inhabituel.

![image](https://github.com/user-attachments/assets/0de6274f-c8fb-4e9e-862e-9a8332f0aaf8)

* La commande `cat www-woodytoys-lab.conf` permet de voir la configuration du fichier www-woodytoys-lab.conf. En Remarquant la ligne DirectoryIndex à été configuré sur home.html 

![image](https://github.com/user-attachments/assets/39cd7910-d8e1-4c74-89c8-8c0f7fc2afdd)


### Description du problème:
Le fichier www-woodytoys-lab.conf a été configuré sur un html qui n'a pas été créer, en conséquence la machine ne trouve pas à page et renvoie un error404.

![image](https://github.com/user-attachments/assets/39cd7910-d8e1-4c74-89c8-8c0f7fc2afdd)

### Proposition de solution:
* La suppression de la ligne DirectoryIndex home.html est conseillé.
* Ensuite redémarrer la machine ou reload le service permet à la machine de prendre en compte les modifications récentes.

![image](https://github.com/user-attachments/assets/0a349f24-9995-4e7b-a7a7-239452d6eb9a)



