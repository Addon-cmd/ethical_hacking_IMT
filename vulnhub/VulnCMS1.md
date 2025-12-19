# Introduction to VulnCMS: 1 — Vulhub - Jules Morice

---

## Introduction  

Dans cette machine VulnHub intitulée VulnCMS-1, j’ai étudié une application web volontairement vulnérable afin de mettre en pratique une méthodologie classique de test d’intrusion.
L’objectif principal de ce challenge est d’identifier une vulnérabilité au niveau d’un CMS exposé sur un serveur web, d’obtenir un accès initial à la machine, puis de réaliser une escalade de privilèges jusqu’à l’utilisateur root.

Cette machine permet de travailler les notions suivantes :

reconnaissance réseau,

analyse de services,

identification de CMS vulnérables,

exploitation applicative,

post-exploitation et élévation de privilèges.

---

### Vulhub

Je récupère l'adresse IP de la machine distante avec Netdiscover sudo netdiscover.
Je commence par trouver l’adresse IP de la victime.

![alt text](image.png)

Je lance Nmap pour scanner les ports de la machine distante.

![alt text](image-1.png)

Je a un serveur SSH sur le port 22 puis 4 serveurs Nginx 1.14.0 sur 4 ports différents : 80, 5000 (Wordpress 5.7.2), 8081 et 9001 (Drupal 7).

J'effectue un scan agressif avec -A drapeau.
nmap -A <IP>

![alt text](image-2.png)

L'application web en,

- Le port 5000 est construit avec WordPress
- Le port 8081 est construit avec Joomla
- Le port 9001 est construit avec Drupal

Je cherche à savoir la version de Drupal avec Drupwn

![alt text](image-3.png)

La version est 7.54, j'ai cherché sur internet et il y à une vulnérable qUI s'appelle Drupalgeddon2 donc je vais essayer de l'exploiter avec metasploit.

Il existe un module de métasploit que je peux utiliser pour exploiter cette vulnérabilité.

![alt text](image-4.png)

Il suffit de fournir l'adresse IP de la victime, le port et le vhost et d'exécuter l'exploit.

![alt text](image-5.png)

Maintenant, j'ai le pied du système. Nous devons travailler vers l'utilisateur.
Lorsque je regarde le répertoire personnel, nous pouvons rencontrer 3 utilisateurs du système comme elliot , ghost et pneull.

![alt text](image-6.png)

Je peux voir que le drapeau de l'utilisateur réside dans le répertoire d'accueil d'elliot. Cependant, nous n’avons pas assez d’autorisations pour l’ouvrir.

Il existe un répertoire misc qui est suspect dans /var/www/html/drupal.

![alt text](image-7.png)

Il y a un fichier appelé pneull.pass qui est lisible par n'importe qui, à l'intérieur du répertoire misc.

![alt text](image-8.png)

Je peux clairement comprendre qu'ils sont les informations d'identification de l'utilisateur Tyrell.

![alt text](image-9.png)

Normalement je peux ssh la la victime via tyrell

![alt text](image-10.png)

Le ssh fonctionne bien ! 

Je peux voir les commandes que cet utilisateur peut exécuter en tant que root.

![alt text](image-11.png)

Journalcl binaire peut être exécuté par cet utilisateur comme root. Je peux trouver un moyen d'augmenter mes privilèges avec ce binaire de GTFOBINS.

J'ai juste besoin d'exécuter le binaire avec des privilèges sudo et d'ajouter! /bin/bash comme dans mon screen.

![alt text](image-12.png)

C'est bon, je possède root !!!

Tout d’abord, je saisis le drapeau de l’utilisateur à partir du répertoire d’accueil d’elliot.

![alt text](image-13.png)

Ensuite, je saisis le drapeau racine à partir du répertoire d'accueil de root.

![alt text](image-14.png)

TERMINER !!