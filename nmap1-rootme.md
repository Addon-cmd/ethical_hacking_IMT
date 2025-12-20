# Fiche de révision Nmap — Jules Morice

## Résumé
Nmap permet :
- Découverte d’hôtes
- Identification rapide des ports/services
- Détection de versions et OS
- Exécution de scripts NSE pour vulnérabilités ou énumérations

Commandes essentielles : `-sn`, `-F`, `-sS`, `-sV`, `-O`, `-A`, `--script`, `-oA`

---

## Objectifs clés
- Vérifier si la cible est en ligne
- Lister rapidement les ports ouverts
- Identifier les versions des services
- Sauvegarder les résultats comme preuve
- Utiliser des scripts NSE basiques (`vuln`, `http-enum`)

---

## Commandes indispensables

### Constructions réseau utilisées pour diriger le trafic vers la bonne application sur un serveur.
```bash
Ports
```
### Nombre disponibles sur n'importe quel ordinateur compatible réseau
```bash
65535 et 1024 bien connus ( standard)
```

---

## Les commandes utiles

### Découverte d’hôte
```bash
nmap -sn TARGET_IP
```

### SynScan
```bash
nmap -sS 
```
### UDP scan
```bash
nmap -sU 
```
### Ajout de verbosté ( + de détails )
```bash
nmap -vv
```

### Scan rapide (top ports)
```bash
nmap -F TARGET_IP
```
---
## Fonctionnement TCP : 

Bon fonctionnement :
![alt text](image.png)

Port fermé :
![alt text](image-1.png)

port ouvert : 
![alt text](image-2.png)

Deux nom pour un SCAN SYN -> Half-Open, Stealth

---

## NULL, FIN et Xmas

NULL
![alt text](image-3.png)

FIN
![alt text](image-4.png)

XMAS
![alt text](image-5.png)

### Scan SYN complet (tous les ports) + sauvegarde
```bash
sudo nmap -sS -p- -T4 TARGET_IP -oN nmap_full_tcp.txt
```

### Détection de version + scripts par défaut (sur ports ciblés)
```bash
sudo nmap -sS -sV -sC -p 22,80,8080 TARGET_IP -oN nmap_svcs.txt
```
-sV = version detection

-sC = scripts NSE par défaut

### Détection OS + traceroute
```bash
sudo nmap -O --traceroute TARGET_IP -oN nmap_os.txt
```

### Scan agressif (tout-en-un) — si autorisé et temps disponible
```bash
sudo nmap -A -p- TARGET_IP -oA nmap_aggressive
```
Génère nmap_aggressive.nmap, .xml, .gnmap

### Scripts NSE utiles
```bash
sudo nmap --script vuln TARGET_IP -oN nmap_vuln.txt
sudo nmap --script http-enum -p 80,8080 TARGET_IP -oN nmap_http_enum.txt
```
## Interprétation rapide des sorties

PORT STATE SERVICE → regarder les lignes open.

À côté du port, lire la VERSION (ex. Apache 2.4.29) → rechercher CVE.

OS details: → confirme Linux/Windows/version approximative.

Fichiers .nmap, .xml → à joindre comme preuves.

Preuves à collecter (format à rendre)

IP cible : TARGET_IP

Ports ouverts : copier ligne PORT STATE SERVICE (ex. 22/tcp open ssh)

Services & versions : ex. OpenSSH 7.6p1, Apache 2.4.29

Résultat NSE pertinent : extrait montrant vulnérabilité/endpoint

Flags : contenu brut (ex. THM{exemple_user_flag})

Fichiers Nmap : joindre nmap_svcs.txt, nmap_aggressive.xml, etc.

## Commandes résumé

```bash
nmap -sn TARGET_IP
nmap -F TARGET_IP
nmap -sS
nmap -sU
nmap -O
nmap -sV
nmap -v
nmap -vv
nmap -oA
nmap -oN
nmap -oG
nmap -A
nmap -T5
nmap -p <port>
nmap -p X-X
nmap --script=<nomduscript>

sudo nmap -sS -p- -T4 TARGET_IP -oN nmap_full_tcp.txt
sudo nmap -sS -sV -sC -p 22,80,8080 TARGET_IP -oN nmap_svcs.txt
sudo nmap -O --traceroute TARGET_IP -oN nmap_os.txt
sudo nmap -A -p- TARGET_IP -oA nmap_aggressive
sudo nmap --script vuln TARGET_IP -oN nmap_vuln.txt
sudo nmap --script http-enum -p 80,8080 TARGET_IP -oN nmap_http_enum.txt
```

