# Jour 3 : déploiement des agents Wazuh (Ubuntu et Windows)

## Objectif
Connecter deux machines surveillées au serveur Wazuh, pour qu'il reçoive leurs logs : une machine Linux (Ubuntu Server) et une machine Windows 11. Un agent est un petit programme installé sur la machine surveillée, qui envoie ses événements au serveur.

## Architecture
| Machine | Rôle | IP du lab | RAM |
|---|---|---|---|
| Wazuh-Server | SIEM (serveur) | 192.168.56.10 | 5 Go |
| Ubuntu-Agent | Machine surveillée (Linux) | 192.168.56.30 | 2 Go |
| Windows-Agent | Machine surveillée (Windows 11) | 192.168.56.20 | 4 Go |

Chaque VM a deux cartes réseau : une carte NAT (accès Internet pour les installations) et une carte host-only (réseau isolé du lab, par lequel les agents joignent le serveur).

## Partie 1 : agent Ubuntu

### Création de la VM par clonage
L'installation d'Ubuntu depuis l'ISO s'est bloquée à deux reprises sur la machine hôte (manque de RAM). J'ai donc cloné le snapshot « J1 - Ubuntu propre » du serveur (Ubuntu à jour, sans Wazuh), ce qui est aussi une pratique courante en entreprise (modèle de machine).

Après le clonage, il faut changer l'identité de la machine :
- nom de la machine : `sudo hostnamectl set-hostname ubuntu-agent`
- identifiant unique : suppression de `/etc/machine-id`, puis `sudo systemd-machine-id-setup`
- adresse IP du lab : modification de `/etc/netplan/50-cloud-init.yaml` (`192.168.56.10` devient `192.168.56.30`), puis `sudo netplan apply`

### Problème : l'IP revenait à .10 après chaque redémarrage
Le fichier de configuration réseau était régénéré à chaque démarrage par cloud-init. Les messages de `cloud-init status` montraient qu'un fichier de configuration que j'avais écrit était invalide (erreur de format YAML), donc ignoré.
**Solution :** désactiver cloud-init sur cette machine avec `sudo touch /etc/cloud/cloud-init.disabled`, puis rétablir l'IP `.30`. Elle a ensuite tenu après redémarrage.

### Installation de l'agent
Depuis le dashboard : Agents > Deploy new agent, paquet DEB amd64, serveur `192.168.56.10`, nom `ubuntu-agent`. La commande générée est exécutée sur la VM, puis le service est démarré avec `systemctl`.

### Vérification
L'agent apparaît dans le dashboard avec l'état **active** (version 4.14.11, groupe `default`).

![Agent Ubuntu actif](../screenshots/01-agent-ubuntu-active.png)

## Partie 2 : agent Windows

### Création de la VM
Windows 11 Enterprise (version d'évaluation), 4 Go de RAM, 2 CPU, disque de 80 Go, EFI, TPM 2.0 et Secure Boot désactivé dans VirtualBox.

### Problèmes rencontrés
1. **Écran noir au démarrage :** avec EFI, l'invite « Press any key to boot from CD or DVD » ne reste affichée que quelques secondes. Quand je la ratais, la VM démarrait sur un disque vide. Il faut appuyer sur une touche tout de suite pour lancer l'installateur, puis ne rien faire aux redémarrages suivants.
2. **Compte Microsoft imposé :** l'installation demandait un compte professionnel ou scolaire. J'ai utilisé un compte local (`labuser`) pour ne pas lier la VM à une identité réelle.
3. **Clavier en QWERTY :** la disposition française (AZERTY) a été ajoutée dans Heure et langue > Langue et région. C'est important pour taper les commandes et mots de passe correctement.
4. **Adresse IP donnée par DHCP :** VirtualBox a attribué une adresse automatique à la carte host-only (`192.168.56.103`). Je l'ai remplacée par une adresse fixe `192.168.56.20` (masque `255.255.255.0`, sans passerelle ni DNS).

### Test de liaison
Le ping de Windows vers le serveur (`ping 192.168.56.10`) répond.

### Installation de l'agent
Dans le dashboard : Agents > Deploy new agent, paquet Windows (MSI), serveur `192.168.56.10`, nom `windows-agent`. La commande générée s'exécute dans PowerShell en administrateur, puis le service est démarré avec `NET START WazuhSvc`.

### Vérification
L'agent Windows doit apparaître dans le dashboard avec l'état **active** et l'IP `192.168.56.20`.

![Agent Windows actif](../screenshots/02-agent-windows-active.png)

## Pourquoi installer les agents sur des VM
Les agents sont placés sur des machines virtuelles isolées, et pas sur mon PC. Les attaques simulées des prochains jours (brute force, tests Atomic Red Team) imitent de vrais comportements malveillants. Sur une VM, un snapshot permet de revenir en arrière en quelques secondes, et le réseau host-only protège mes données personnelles.

## Bonnes pratiques mises en place
- Un snapshot après chaque étape validée (« J3A - agent Ubuntu actif », « J3B - agent Windows actif »).
- Les VM sont démarrées une par une (serveur en premier), pour tenir dans 16 Go de RAM.
- Aucun mot de passe ni certificat dans ce dépôt.

## Ce que j'ai appris
Un agent Wazuh envoie les événements d'une machine à un serveur central, ce qui permet de surveiller plusieurs systèmes différents depuis un seul tableau de bord. J'ai aussi appris qu'une machine clonée garde l'identité de l'original (nom, identifiant unique, IP) et qu'il faut la changer, et que cloud-init peut réécrire la configuration réseau d'un serveur Ubuntu à chaque démarrage.

## Prochaine étape
Jour 4 : installer Sysmon sur Windows et activer la surveillance d'intégrité des fichiers, pour obtenir des logs beaucoup plus riches.
