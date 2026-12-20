# Jour 5 : attaques simulées depuis Kali et détection

## Objectif
Simuler une vraie attaque réseau (reconnaissance puis brute force) depuis Kali Linux et vérifier que Wazuh la détecte, l'associe à la bonne technique MITRE ATT&CK et génère des alertes exploitables.

## Mise en place de Kali
VM Kali Linux (image officielle VirtualBox, 2 Go de RAM, 2 CPU), deux cartes réseau : NAT et host-only (adresse attribuée par DHCP, 192.168.56.104).

## Partie 1 : reconnaissance
```
nmap -sV 192.168.56.20   # Windows-Agent : tous les ports filtrés par le pare-feu
nmap -sV 192.168.56.30   # Ubuntu-Agent : port 22 (SSH) ouvert
```

## Partie 2 : brute force SSH
```
sudo gunzip -k /usr/share/wordlists/rockyou.txt.gz
hydra -l ranim -P /usr/share/wordlists/rockyou.txt ssh://192.168.56.30 -t 4
```

## Résultat dans Wazuh
146 alertes générées en quelques minutes sur `Ubuntu-Agent` :

| Description de la règle | Niveau | Technique MITRE |
|---|---|---|
| sshd: brute force trying to get access to the system | 10 | T1110 (Brute Force) |
| Multiple authentication failures | 10 | T1110 |
| Maximum authentication attempts exceeded | 8 | T1110 |
| sshd: authentication failed | 5 | T1110.001, T1021.004 (Lateral Movement) |

![Alertes de brute force SSH](../screenshots/10-bruteforce-ssh-alert.png)

Vue d'ensemble des événements MITRE ATT&CK sur Windows-Agent durant la période (incluant les techniques générées par l'activité normale du système) :

![Événements MITRE ATT&CK](../screenshots/08-mitre-attck-events.png)

Vue par tactique/technique, avec compteurs d'alertes :

![Framework MITRE ATT&CK - tactiques](../screenshots/09-mitre-framework-tactics.png)

## Problèmes rencontrés et solutions
1. **Confusion entre deux VM Kali** : d'anciens fichiers d'un autre module de cours portaient le même nom. Suppression de l'ancienne VM et réimport propre.
2. **Pare-feu Windows bloquant le scan** : changement de cible vers Ubuntu-Agent, moins restrictive par défaut.
3. **Erreur de syntaxe hydra** (`ss://` au lieu de `ssh://`), corrigée en retapant la commande.
4. **Fichier de mots de passe compressé** : décompression avec `gunzip -k` avant de relancer l'attaque.

## Ce que j'ai appris
La reconnaissance peut être bloquée silencieusement par un pare-feu. Un brute force SSH génère un volume d'alertes très reconnaissable, avec plusieurs règles qui se déclenchent à des seuils différents. Une même alerte peut être associée à plusieurs techniques MITRE à la fois.

## Prochaine étape
Jour 6 : écrire une règle de détection personnalisée et mettre en place une réponse automatique (Active Response).
