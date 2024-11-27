# Rapport d'erreur
## Situation 1
### Identification de l'erreur:
L'utilisation des commandes ping et dig montre que le pc direction ne reçoit pas de réponse.
![image](https://github.com/user-attachments/assets/ddddbef0-1520-4f07-9158-4149be6c097f)
### Collecte de symptômes:
La commande dig sur le pc direction montre que il y a un problème sur le serveur SOA au niveau de allow-recursion qui n'est pas disponible.En faisant une capture Wireshark, la demande du pc direction a été refusé par le résolveur.
![image](https://github.com/user-attachments/assets/d4e7a106-9bc2-4823-ba48-db66f80cee18)

![image](https://github.com/user-attachments/assets/0c5100dd-27cb-43a5-a8a5-eff0cb92fdc2)

