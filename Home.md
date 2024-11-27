# Rapport d'erreur
## Situation 1
### Identification de l'erreur:
L'utilisation des commandes ping et dig montre que le pc direction ne reçoit pas de réponse.

![image](https://github.com/user-attachments/assets/ddddbef0-1520-4f07-9158-4149be6c097f)
### Collecte de symptômes:
La commande dig sur le pc direction montre que il y a un problème sur le serveur SOA au niveau de allow-recursion qui n'est pas disponible.En faisant une capture Wireshark, la demande du pc direction a été refusé par le résolveur.

![image](https://github.com/user-attachments/assets/016ed769-13c8-48ec-8580-4b4dc4577bc3)
![image](https://github.com/user-attachments/assets/d4e7a106-9bc2-4823-ba48-db66f80cee18)
![image](https://github.com/user-attachments/assets/0c5100dd-27cb-43a5-a8a5-eff0cb92fdc2)

### Description du problème:
En inspectant avec la commande nano named.conf. Dans le fichier named.conf de la machine resolver, la directive allow-recursion n'est pas bien configurer. En conséquence lke resolver refuse tous autre ip à part 192.168.1.0/24 et 127.0.0.1/32.

![image](https://github.com/user-attachments/assets/e831c35c-e4cd-47e6-a3ee-3ee28543163a)

### Proposition de solution:
Pour résoudre ce problème, il faudra utiliser la commande nano named.conf et changer l'ip de allow-recursion 192.168.1.0/24 en 192.168.0.0/24 et faire un backup de ce fichier. Ensuite faire un redémarrage du machine resolver puis re ouvrir à l'aide de la commande named ou named -g. 

