# Rapport WireShark
***
## Outils utilisés lors des analyse
1. GNS3
2. WireShark sur la ligne de pc Direction
3. La théorie du syllabus
4. Chat GPT(pour avoir des informations précises)
***

## Protocole Web
* La commande `links http://www.woodytoys.lab` et la commande `links http://blog.woodytoys.lab` utilisées dans le pc Direction qui a permit a Wireshark de capturer les demandes, les réponses et les échange entre le pc et la machine qui permet d'avoir plus d'information sur le http.

![image](https://github.com/user-attachments/assets/8a1d0477-a920-49d4-a2a9-6a8422c4c895)
![image](https://github.com/user-attachments/assets/ea7fa2da-9092-4491-9557-b51cd510eb6c)

* Sur base de ces photos, le client(192.168.0.11) qui communique avec la machine(192.168.0.4). Pour la trame 54 et 56, le client utilise le port 42788 et le port 80 pour la machine. Et Pour les trames 66 et 68, le client utilise le port 35288 et le port 80 pour la machine.
> * Remarquons que la machine utilise toujours le port 80 car en théorie l'HTTP utilise par défaut le port réservé (80) (sauf si il utilise la version sécurisée par encapsulation TLS qui utilise le port TCP 443) et le client un port éphémères.

![image](https://github.com/user-attachments/assets/a5f7d4f6-e14d-47e3-af00-8a9b25f61637)
![image](https://github.com/user-attachments/assets/b224721f-1181-4e60-bbb1-0cd919e83f7f)
![image](https://github.com/user-attachments/assets/5bfd0811-0ea8-4c20-a245-59e48b52fa0e)


* En cliquant sur les trames 17, 54 et 66 montrent que les requêtes HTTP qui contient la méthode avec le type de requête GET, l'URI demandé par le client, et la version du HTTP (1.1). Et un peu plus en bas, les paramètre optionnel est montré (ici, on est dans une version 1.1, le Host sera donc obligatoire) qui contient le FQDN du serveur.

![image](https://github.com/user-attachments/assets/659d26c3-360d-4848-9324-4d2b9399e449)
![image](https://github.com/user-attachments/assets/a1ef6a16-65b4-49b1-9e55-1413a0472761)

* Les trames 56 et 68 montrent que la machine a bien pris en compte des demandes(200 OK) et renvoie un réponse(Content-type text/html) avec sa taille de data(Content-length 41 bytes) au client.

![image](https://github.com/user-attachments/assets/8a1d0477-a920-49d4-a2a9-6a8422c4c895)
![image](https://github.com/user-attachments/assets/de7d470b-3c64-42df-a943-1d4964369cf7)

* En enquêtant les trames 54 et 56, des informations sur la connexion son aussi montrer. Remarquons que l'http utilise la couche de transport TCP, ce qui est normal(vu dans la théorie de TCP, la partie USAGE montre bien que l'HTTP utilise le TCP pour les échanges en WEB). Remarquons que dans la ligne Conversion completeness montre que la conversion a bien été ouvert par SYN, SYN+ACK, ACK et refermé par FIN, ACK FIN, ACK. Le RST est absent qui montre que la conversion n'a pas été fermé brutalement.

![image](https://github.com/user-attachments/assets/d697b2cb-2e45-48db-a528-d7afb4da727e)
![image](https://github.com/user-attachments/assets/3efe9136-fde0-4f6c-b0f2-d40037d1a63d)

* Les trames 66 et 68 montrent avec plus de précision une connexion TCP car le filtre utilisé ne se limite pas qu'au message HTTP mais aussi aux échange TCP. A chaque trame, les échanges ont la séquence envoyée et le Acknowledgment. 
> *  La conversion contient toujours "Three Way Handshake" dont la conversion ouvert par SYN, SYN+ACK, ACK (les trois premières ligne)et refermé par FIN, ACK FIN, ACK(les trois dernières lignes).
> *  Les lignes 4 à 7 montrent (contenant des données applicatives) dont la ligne 4 qui correspond à la requête Get envoyée par le client, la ligne 5 montre que le serveur accuse réception du segment TCP de la requête, la ligne 6 contient des message applicatifs de la réponse HTTP et la ligne 7 donne les informations sur l'accusé de réception TCP et la validation de la réception de la réponse HTTP.
> * Il n'y a pas de RST, montrant que la conversion n'a pas été fermé brutalement.

![image](https://github.com/user-attachments/assets/dd514b7b-ca2f-4d35-bd79-77d6acf7b777)

### Comparaison avec le HTTP version 2 et version 3
> (les traces sont repris du site Wireshark https://wiki.wireshark.org/http2 , https://medium.com/@gulsahyarar/tcp-3-way-handshake-http-protocol-and-packet-capture-with-wireshark-7115ae62f7aa et Arens Benjamin(demandé et confirmer))
* La différence entre HTTP1, HTTP2 et HTTP3 :
1. La version 1 ré-utilise une même connexion TCP pour économiser le temps d'ouverture et de fermeture mais a un impact sur les requêtes car si la précédente est lente les autres seront ralentit tandis que la version 2 utilise le multiplexage des requêtes (permet d'avoir une gestion de plusieurs requêtes en parallèle sans contrainte d'ordonnancement) afin d'éviter le problème rencontrer dans la version 1 et la version 3 utilise le QUIC (utiliser par dessus du UDP, il est comme le UDP mais contient plus de fonctionnalités comme le contrôle de flux et la fiabilité) pour éviter l'établissement de connexion TCP (Three-Way Handshake) et le blocage des données.
2. La version 1 utilise le port 80 (par défaut) mais la version 2 et 3 utilise le TLS(plus sécurisé) en conséquence ils utilisent le port 443.
3. Le format textuel est utilisé par HTTP1 mais par la suite cela a été changé par un encodage binaire pour éviter le surcharge de données.
4. Pour éviter le surcharge de données, les versions 2 et 3 contiennent une compression en en-tête (HPACK pour HTTP2 et QPACK pour le HTTP3) mais la version 1 n'a pas de compression.

![image](https://github.com/user-attachments/assets/0dea29bf-2a56-4011-b1d9-58c9c2868c37)
![image](https://github.com/user-attachments/assets/e3a2dac9-5635-4e7f-9f20-a489f85784e5)
![image](https://github.com/user-attachments/assets/c6a059ce-5da0-4662-9ded-59e18b0b0ee2)
(les photos ci-dessus prisent sur le site Wireshark et demandées à Benjamin Arens)
![image](https://github.com/user-attachments/assets/35c7d4ce-d39a-4303-bc82-b3f91291288b)
(la photo ci-dessus montre bien que La version 2 de HTTP utilise le multiplexage pour traiter plusieurs requêtes sur une seule connexion TCP, c'est une capture de Arens Benjamin)

![image](https://github.com/user-attachments/assets/a80cb43c-a722-4794-b61b-cf30cfe4da29)

(La photo ci-dessus montre une capture de http3 trouvée sur le site medium, je n'ai pas réussi à trouvé des captures HTTP3 complet)

***

## Protocole TCP et UDP
* La couche de transport TCP est fiable(l'expéditeur est assurer si les messages sont bien reçus par le receveur), avec une connexion orientée(la communication des machines commencent par une demande pour vérifier si l'autre machine est disponible pour une communication) et le TCP fonctionne en mode flux de octets (les données sont envoyées une par une ou bloc par bloc sans délimitation et donc les octets peuvent être regrouper pour être envoyer ou les blocs peuvent être séparer en plusieurs parties pour être envoyer).
* La connexion utilise bien le "Three-Way Handshake", elle commence bien par SYN, SYN+ACK, ACK(représenter sur les trames 46, 47 et 48) pour montrer que la machine 192.168.0.10 demande une communication vers la machine 192.168.0.4. la machine receveur accepte et renvoie son ACK vers la machine expéditeur. Et l'expéditeur renvoie sa séquence et le numéro d'accusé de réception. La fermeture de la connexion (démontrer sur les trames 53, 54 et 57) est montrer par FIN, ACK FIN et ACK(théoriquement). Cette fermeture sans RST montre que la connexion est fonctionnel et donc la connexion n'a pas été fermé brutalement.
* Sur les trames 50 et 52, les séquence et les acknowledgment ont fortement changé, ce changement correspond à l'échange entre l'émetteur et le receveur. Le receveur envoie une séquence de 1 et un acknowledgment de 616 et l'émetteur renvoie une séquence de 616 et un acknowledgment de 304.
   
![image](https://github.com/user-attachments/assets/0a73b3ce-42ac-4846-a665-372163b37f3f)
![image](https://github.com/user-attachments/assets/c719c6a9-cc83-4a02-91cd-b02eab40db34)
![image](https://github.com/user-attachments/assets/30dcdef5-20d1-4e08-87ef-349334e8cf31)

* Le protocole applicatif HTTP utilise le protocole TCP pour les demandes exigentes.
> * Besoin d'assurer qu'il n'y a pas de perte de données
> * Les données ne sont pas corrompues par des erreurs lors des échanges
> * Avoir une communication stable lors des échanges (TCP ajuste la vitesse d'envoi des données selon la capacité du réseau et du destinataire, ce qui évite les surcharges et les pertes de données)

![image](https://github.com/user-attachments/assets/d169ef4a-be3e-4f5d-9646-e64bc8f44285)
![image](https://github.com/user-attachments/assets/da3165ac-58e1-4459-b55f-c4d6ee8b5097)

* La couche de transport UDP est totalement l'inverse du protocole TCP, elle est non fiable(l'expéditeur n'assure pas si les messages sont bien reçus par le receveur), qui n'a pas de connexion orientée(la communication des machines ne font pas de demande pour vérifier si l'autre machine est disponible pour une communication) et le UDP fonctionne en mode datagramme (les données sont envoyées sous forme d'un bloc bien délimité en une pièce).
* Différent du protocole TCP, l'UDP n'a pas besoin de vérifier la connexion entre les machines et donc ne contient pas de "Three-Way Handshake". Ce type de protocole contient en en-tête un port source, un port de destination, un checksum(l'UDP contient quand même un checksum qui dit qu'il a une erreur mais ne précise pas plus), un champ length et un data octet. Inversement, le protocole TCP contient beaucoup plus dans l'en-tête dont le port source, le port de destination, le numéro de séquence, le numéro du acknowlegment, le data, le Window, les flags, un checksum, des options et un urgent pointer.

![image](https://github.com/user-attachments/assets/4ae7fdf6-4f17-4ca2-aa93-6de86b7635f7)
![image](https://github.com/user-attachments/assets/04789318-d4fb-4d1e-8781-34f66df38b6c)

* Cette capture Wireshark est une communication entre mon pc et le site Youtube en regardant une vidéo. Les échanges sont très rapides et il n'y a pas eu de vérification de connexion (comme expliquer précédemment).
* En cherchant plus en profondeur, les caractéristiques du UDP sont bien montrer avec le port source (443), le port de destination(54434), la longueur du data(1231), le checksum et le data.
* Cette échange avec le WEB où c'était une vidéo, l'utilisation du UDP est avantagé car cette échange à besoin d'être rapide avec un transport léger. Pour visionner la vidéo, l'échange doit être rapide et éviter des délais (éviter de s'arrêter lors d'une perte de paquets). Et donc l'utilisation de ce protocole est plus adapté pour apporter une expérience plus fluide, plus rapide et plus agréable.

***

## Protocole Mail
(l'une des captures a été trouvée sur le site https://wiki.wireshark.org/SampleCaptures)
* La couche applicative MAIL utilise une protocole SMTP(pour l'envoie) et POP/IMAP(pour la récupérations de mails). Chaque fois qu'il y a le protocole SMTP, les commandes sont plus visible sur la ligne des trames (10, 18, 20, 26, 27, 29, 30, 32, 33, 34, 38, 40, 42, 44 et 45) HELO, MAIL FROM, RCPT TO, DATA et QUIT.
* Le mail utilise une connexion TCP (et donc commence par un Three-Way Handshake où les trames 7, 8 et 9 le montrent et finis avec SYN, SYN ACK, ACK). Cette couche applicatives utilise des commandes textuelles(visible pour l'humain) et fonctionne comme le HTTP(client/serveur) qui reste à l'écoute des requêtes puis répond lorsque le client s'adresse à lui.
* Puisque les échanges ne sont pas instantanées, le mail utilise le TCP comme couche de transport afin d'assurer la fiabilité et la connexion(actuellement les échanges de mail sont sécurisées par une encapsulation avec le couche de chiffrement TLS).

![image](https://github.com/user-attachments/assets/56e5da9b-f586-4a0d-a505-45286c45c6b2)

* Sur cette capture, des échanges en protocole IMAP(permet la consultation des messages tout en gardant ceux-ci sur le serveur. C'est plus pratique pour centraliser la gestion des emails sur le serveur.) sont montrés. En cherchant plus en profondeur, des informations sont plus visibles dont les commandes utilisées par IMAP comme LOGIN, SELECT, FETCH, CLOSE(normalement la fermeture de l'IMAP se fait en utilisant LOGOUT),etc.
* Les échanges sur cette capture montre (comme la théorie), dans l'en-tête, que l'expéditeur et le destinataire sont bien entouré avec des <>. L'utilisation du Follow TCP stream montre plusieurs informations intéressantes comme la version du MIME (1.0), le content-type (text/plain; charset="ISO-8859-1"), les multipart(où les plus souvent sont des multipart/mixed qui sert à annoncer que le corps du message présente plusieurs parties) et le Message-ID sont aussi montrés

![image](https://github.com/user-attachments/assets/1322e4ff-8923-4a29-a4bc-b49d93276cf6)
![image](https://github.com/user-attachments/assets/297b24d6-47a7-49ab-b5b5-adb32877f102)
![image](https://github.com/user-attachments/assets/6dc9c3c4-7cdf-4454-a621-896f62c1c7d4)

* Les échanges sur les captures ci-dessous montre (comme la théorie), dans l'en-tête, que l'expéditeur et le destinataire sont bien entouré avec des <>. L'utilisation du Follow TCP stream montre plusieurs informations intéressantes comme la version du MIME (1.0), le content-type (text/plain; charset="ISO-8859-1"), les multipart et le Message-ID sont aussi montrés

![image](https://github.com/user-attachments/assets/1cd1b500-8f5c-4295-a95b-6b3e0d30d148)
![image](https://github.com/user-attachments/assets/9d8287eb-cd3b-4c96-991e-f28a80a8a848)

