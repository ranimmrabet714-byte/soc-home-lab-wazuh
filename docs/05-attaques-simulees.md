# Jour 5 : attaques simulées depuis Kali et détection

## Objectif
Simuler une vraie attaque réseau (reconnaissance puis brute force) depuis une machine attaquante (Kali Linux) et vérifier que Wazuh la détecte, l'associe à la bonne technique MITRE ATT&CK et génère des alertes exploitables.

## Mise en place de Kali
VM Kali Linux (image officielle VirtualBox, 2 Go de RAM, 2 CPU), avec les mêmes deux cartes réseau que les autres machines du lab :
- Adapter 1 : NAT (accès Internet pour les mises à jour et l'installation d'outils)
- Adapter 2 : Host-only (réseau du lab, adresse attribuée par DHCP : 192.168.56.104)

Contrairement aux agents, Kali n'a pas besoin d'IP fixe : c'est la machine attaquante, pas une cible surveillée.

## Partie 1 : reconnaissance

### Scan de Windows-Agent
```
nmap -sV 192.168.56.20
```
Résultat : tous les ports scannés apparaissent "filtered" (aucune réponse). Le pare-feu Windows bloque silencieusement les sondes de nmap, sans générer d'alerte visible côté Wazuh. C'est un comportement de défense de base normal.

### Scan de Ubuntu-Agent
```
nmap -sV 192.168.56.30
```
Le port 22 (SSH) apparaît ouvert, comme attendu puisque OpenSSH a été installé sur cette machine au jour 1.

## Partie 2 : brute force SSH

### Outil utilisé
Hydra, un outil d'attaque par force brute contre des services d'authentification (SSH, FTP, RDP, etc.), inclus dans Kali Linux.

### Préparation du dictionnaire
```
sudo gunzip -k /usr/share/wordlists/rockyou.txt.gz
```
rockyou.txt est une liste de plusieurs millions de mots de passe courants, souvent utilisée en test d'intrusion.

### Commande d'attaque
```
hydra -l ranim -P /usr/share/wordlists/rockyou.txt ssh://192.168.56.30 -t 4
```
- `-l ranim` : nom d'utilisateur ciblé
- `-P ...` : liste de mots de passe à essayer un par un
- `-t 4` : 4 tentatives en parallèle

L'attaque a tourné quelques minutes, générant plusieurs centaines de tentatives de connexion échouées. L'objectif n'était pas de trouver le vrai mot de passe, mais de produire un volume d'échecs d'authentification représentatif d'une vraie attaque.

## Résultat dans Wazuh
146 alertes générées en quelques minutes sur `Ubuntu-Agent`, dont plusieurs variantes :

| Description de la règle | Niveau | Technique MITRE |
|---|---|---|
| sshd: brute force trying to get access to the system | 10 | T1110 (Brute Force) |
| Multiple authentication failures | 10 | T1110 |
| Maximum authentication attempts exceeded | 8 | T1110 |
| sshd: authentication failed | 5 | T1110.001, T1021.004 (Lateral Movement) |
| syslog: User missed the password more than one time | 10 | T1110 |

![Alertes de brute force SSH dans MITRE ATT&CK](../screenshots/09-bruteforce-ssh-alert.png)

Wazuh a non seulement détecté l'attaque, mais a aussi classé certaines alertes comme relevant du **mouvement latéral** (T1021.004), car une tentative de connexion SSH répétée depuis une autre machine du réseau peut indiquer qu'un attaquant essaie de rebondir d'une machine compromise vers une autre.

## Problèmes rencontrés et solutions

### 1. Confusion entre deux VM Kali
D'anciens fichiers Kali (issus d'un autre module de cours, datés d'octobre) portaient le même nom que l'archive téléchargée pour ce projet, ce qui a provoqué un démarrage sur une VM corrompue (erreur GRUB "normal.mod not found"). Solution : suppression de l'ancienne VM dans VirtualBox et réimport propre depuis l'archive officielle téléchargée pour ce projet.

### 2. Pare-feu Windows bloquant le scan
Le scan nmap contre Windows-Agent n'a renvoyé aucune information exploitable, le pare-feu filtrant silencieusement les sondes. Changement de cible vers Ubuntu-Agent, moins restrictive par défaut, pour obtenir une détection exploitable.

### 3. Erreur de syntaxe dans la commande hydra
Une première tentative avec `ss://` au lieu de `ssh://` a échoué. Correction en retapant la commande avec attention.

### 4. Fichier de mots de passe compressé
Hydra a renvoyé une erreur "File for passwords not found" car `rockyou.txt` est livré compressé (`.gz`) dans Kali. Décompression avec `gunzip -k` avant de relancer l'attaque.

## Ce que j'ai appris
- La reconnaissance (scan de ports) est une étape que les défenses de base (pare-feu) peuvent bloquer silencieusement, sans que ça apparaisse comme une alerte.
- Un brute force SSH génère un volume d'alertes très reconnaissable dans un SIEM, avec plusieurs règles qui se déclenchent à des seuils différents (échec simple, échecs répétés, dépassement du nombre maximal de tentatives).
- Une alerte peut être associée à plusieurs techniques MITRE à la fois (ici T1110 et T1021.004), ce qui reflète qu'une même action peut avoir plusieurs significations selon le contexte.

## Prochaine étape
Jour 6 : écrire une règle de détection personnalisée et mettre en place une réponse automatique (Active Response) pour bloquer l'IP de l'attaquant après un certain nombre d'échecs.
