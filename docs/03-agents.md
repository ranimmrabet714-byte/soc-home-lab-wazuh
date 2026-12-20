# Jour 3 : déploiement des agents Wazuh (Ubuntu et Windows)

## Objectif
Connecter deux machines surveillées au serveur Wazuh, pour qu'il reçoive leurs logs : une machine Linux (Ubuntu Server) et une machine Windows 11.

## Architecture
| Machine | Rôle | IP du lab | RAM |
|---|---|---|---|
| Wazuh-Server | SIEM (serveur) | 192.168.56.10 | 5 Go |
| Ubuntu-Agent | Machine surveillée (Linux) | 192.168.56.30 | 2 Go |
| Windows-Agent | Machine surveillée (Windows 11) | 192.168.56.20 | 4 Go |

## Partie 1 : agent Ubuntu

### Création de la VM par clonage
L'installation d'Ubuntu depuis l'ISO s'est bloquée à deux reprises (manque de RAM sur l'hôte). Clonage du snapshot « J1 - Ubuntu propre » du serveur, puis changement d'identité : nom de machine, `machine-id`, IP (`192.168.56.10` devenu `192.168.56.30`). Désactivation de cloud-init (`sudo touch /etc/cloud/cloud-init.disabled`), car il réécrivait l'IP à chaque démarrage.

### Installation de l'agent
Depuis le dashboard : Agents > Deploy new agent, paquet DEB amd64, serveur `192.168.56.10`, nom `ubuntu-agent`.

### Vérification
![Agent Ubuntu actif](../screenshots/01-agent-ubuntu-active.png)

## Partie 2 : agent Windows

### Création de la VM
Windows 11 Enterprise (évaluation), 4 Go de RAM, 2 CPU, disque de 80 Go, EFI, TPM 2.0, Secure Boot désactivé.

### Problèmes rencontrés
- Écran noir au démarrage lié à l'invite « Press any key to boot from CD or DVD » manquée.
- Compte Microsoft imposé : utilisation d'un compte local (`labuser`).
- Clavier en QWERTY : ajout de la disposition française.
- Adresse IP en DHCP par défaut : remplacée par une IP fixe `192.168.56.20`.

### Installation de l'agent
Depuis le dashboard : Agents > Deploy new agent, paquet Windows (MSI), serveur `192.168.56.10`, nom `windows-agent`. Commande exécutée dans PowerShell en administrateur, puis démarrage du service.

### Vérification
![Agent Windows actif](../screenshots/04-agent-windows-active.png)

## Pourquoi installer les agents sur des VM
Les attaques simulées des jours suivants imitent de vrais comportements malveillants. Sur une VM, un snapshot permet de revenir en arrière en quelques secondes, et le réseau host-only protège les données personnelles de la machine hôte.

## Ce que j'ai appris
Un agent Wazuh envoie les événements d'une machine à un serveur central. Une machine clonée garde l'identité de l'original (nom, identifiant unique, IP) et il faut la changer ; cloud-init peut réécrire la configuration réseau d'un serveur Ubuntu à chaque démarrage.

## Prochaine étape
Jour 4 : installer Sysmon sur Windows et activer la surveillance d'intégrité des fichiers.
