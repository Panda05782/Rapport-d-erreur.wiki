# Rapport d'erreur
## Situation 1
### Identification de l'erreur:
L'utilisation des commandes ping et dig montre que le pc direction ne reçoit pas de réponse.

![image](https://github.com/user-attachments/assets/ddddbef0-1520-4f07-9158-4149be6c097f)

### Collecte de symptômes:
La commande dig sur le pc direction montre que il y a un problème sur le serveur SOA au niveau de allow-recursion qui n'est pas disponible.En faisant une capture Wireshark, la demande du pc direction a été refusé par le résolveur mais il a bien reçu une demande du client.

![image](https://github.com/user-attachments/assets/016ed769-13c8-48ec-8580-4b4dc4577bc3)
![image](https://github.com/user-attachments/assets/d4e7a106-9bc2-4823-ba48-db66f80cee18)
![image](https://github.com/user-attachments/assets/0c5100dd-27cb-43a5-a8a5-eff0cb92fdc2)

### Description du problème:
En inspectant avec la commande nano named.conf. Dans le fichier named.conf de la machine resolver, la directive allow-recursion n'est pas bien configurer. En conséquence le resolver refuse une requête de tous autres ip à part 192.168.1.0/24 et 127.0.0.1/32.

![image](https://github.com/user-attachments/assets/e831c35c-e4cd-47e6-a3ee-3ee28543163a)

### Proposition de solution:
Pour résoudre ce problème, il faudra utiliser la commande nano named.conf et changer l'ip de allow-recursion 192.168.1.0/24 en 192.168.0.0/24 et faire un backup de ce fichier. Ensuite faire un redémarrage du machine resolver puis re ouvrir à l'aide de la commande named ou named -g. 


## Situation 2
### Identification de l'erreur:
l'utilisation de la commande nslookup www.woodytoys.com montre que le serveur ne trouve pas ce site, mais le site google est bien accesible.

![image](https://github.com/user-attachments/assets/0fba929d-3d95-417f-bd05-3448a948d6b7)

### Collecte de symptômes:
Dans le serveur SOA, la commande netstat -nltpu indique que l’adresse configurée est l'ip 127.0.0.1 et non 192.168.0.0.

![image](https://github.com/user-attachments/assets/eb6ab225-3201-456f-aab5-28ce93d8eac6)

### Description du problème:
Dans le fichier named.conf du serveur SOA, on remarque que la directive listen-on est seulement configurée sur l'adresse 127.0.0.1 ceux qui empêche tous autres client à entrer en connexion aux services DNS

![image](https://github.com/user-attachments/assets/945997f0-d611-4624-90c0-80c0ccafd820)

### Proposition de solution:
La commande nano named.conf dans la console de la machine SOA pourra modifier la configuration du listen-on pour ajouter une adresse publique. Ensuite il faudra backup le fichier et redémarrer la machine pour qu'elle fonctionne correctement.


## Situation 3
### Identification de l'erreur:
La commande dig montre que le client reçoit pas de bonne réponse de la part du resolver et ne reçoit pas de réponse de la part du SOA.

![image](https://github.com/user-attachments/assets/a901b73d-18ce-4935-b23f-cfde7f0cf2eb)
![image](https://github.com/user-attachments/assets/573a4b72-3d8a-421c-8d94-f25a2359e52c)

### Collecte de symptômes:
En appliquant la commande cat named.conf dans la machine resolver, la configuration n'est pas complète.

![image](https://github.com/user-attachments/assets/8454606f-4d98-458a-8dfc-dd9f05ee36f1)

### Description du problème:
Dans le fichier named.conf de la machine resolver. deux zones ne sont pas configurés dont la zone "woodytoys.lab" et la zone "0.168.192.in-addr.arpa".

![image](https://github.com/user-attachments/assets/7907bf83-9897-4940-b553-6eb670dd17f4)

### Proposition de solution:
Déclarer les deux zones manquants dans la machine resolver pour que le resovler fasse un lien avec la machine SOA. Et redémarrer les machines du côté client pour assurer qu'elles vont bien fonctionner

## Problème général:
Dans tous les situations le forward only manque dans la configuration des zones dans le fichier named.conf de la machine resolver.

