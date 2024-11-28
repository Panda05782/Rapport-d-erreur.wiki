# Rapport d'erreur
# Wu Jiale 27/11/2024 1TL2 et 2TM1
## Situation 1
### Identification de l'erreur:
L'utilisation des commandes ping et dig montre que le pc direction ne reçoit pas de réponse (même le www.woodytoys.lab ne reçoit pas de réponse).

![image](https://github.com/user-attachments/assets/ddddbef0-1520-4f07-9158-4149be6c097f)
![image](https://github.com/user-attachments/assets/a490a8b0-0fca-4f96-be09-6e5169b58df1)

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

![Capture d'écran 2024-11-27 212254](https://github.com/user-attachments/assets/b8c93d6b-6360-49d5-b926-a83b223f108d)
![Capture d'écran 2024-11-27 212254](https://github.com/user-attachments/assets/20d1229d-3901-4657-b4ff-81a0f1bd5602)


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
La commande nano named.conf dans la console de la machine SOA pourra modifier la configuration du listen{127.0.0.1;}; en listen-on{any;}; pour ajouter une adresse publique. Ensuite il faudra backup le fichier et redémarrer la machine pour qu'elle fonctionne correctement.

![Capture d'écran 2024-11-27 213022](https://github.com/user-attachments/assets/d1778428-d6d2-4ea3-9d99-f7eded23745d)


## Situation 3
### Identification de l'erreur:
Le client peut être en contact avec le réseau externe mais ne peut pas ping un réseau interne

![image](https://github.com/user-attachments/assets/29c2d778-9554-44b9-b44d-241fc67ddd5d)

### Collecte de symptômes:
En appliquant la commande dig @192.168.0.3 www.woodytoys.lab sur le pc direction et la machine resolver, le résultat obtenu est correct avec l'IP 192.168.0.4
![image](https://github.com/user-attachments/assets/598004e9-fc60-4f0a-b09e-31d69ee9f314)
![image](https://github.com/user-attachments/assets/99bcc441-31b7-4b0f-8776-e6e0f3c26512)

Par contre si j'utilise la commande dig @192.168.0.2 www.woodytoys.lab je ne reçoit pas de réponse.

![image](https://github.com/user-attachments/assets/e255b1c1-9b6c-4bcb-b09a-3b34cf9ee223)
![image](https://github.com/user-attachments/assets/11fba135-f272-4055-b477-4ef55eb5afae)


### Description du problème:
En appliquant la commande cat named.conf dans la machine resolver, la configuration n'est pas complète. Dans le fichier named.conf de la machine resolver deux zones ne sont pas configurés dont la zone "woodytoys.lab" et la zone "0.168.192.in-addr.arpa".

![image](https://github.com/user-attachments/assets/8454606f-4d98-458a-8dfc-dd9f05ee36f1)
![image](https://github.com/user-attachments/assets/7907bf83-9897-4940-b553-6eb670dd17f4)

### Proposition de solution:
Déclarer les deux zones manquants dans la machine resolver pour que le resovler fasse un lien avec la machine SOA. Et redémarrer les machines du côté client pour assurer qu'elles vont bien fonctionner

![Capture d'écran 2024-11-27 214334](https://github.com/user-attachments/assets/23b399c6-5297-4d00-805d-083ed15c1c88)

## Problème général:
Dans tous les situations le forward only manque dans la configuration des zones dans le fichier named.conf de la machine resolver (situation 1 et situation 2). Et dans la situation trois, les deux zones qui comportent le forward only n'a pas été créer.

![image](https://github.com/user-attachments/assets/a8763307-5a3b-4bd7-abbd-7da7e0c1ebc9)
