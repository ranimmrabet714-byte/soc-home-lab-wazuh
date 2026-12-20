# Jour 1 : préparation et architecture du lab

## Objectif
Préparer l'environnement de virtualisation et concevoir l'architecture réseau du laboratoire avant toute installation.

## Architecture retenue

![Schéma d'architecture](../architecture-lab.png)

| Machine | Rôle | IP (réseau du lab) | RAM |
|---|---|---|---|
| Wazuh Server | SIEM (indexer, manager, dashboard) | 192.168.56.10 | 5 Go |
| Windows 11 | Machine surveillée (agent + Sysmon) | 192.168.56.20 | 4 Go |
| Ubuntu Server | Machine surveillée (agent) | 192.168.56.30 | 1,5-2 Go |
| Kali Linux | Machine attaquante | prévue 192.168.56.40 (attribuée en pratique par DHCP : 192.168.56.104) | 2 Go |

Chaque machine dispose de deux cartes réseau virtuelles :
- une carte **NAT**, pour l'accès à Internet (téléchargements, mises à jour) ;
- une carte **host-only** (192.168.56.0/24), un réseau isolé propre au lab, par lequel les agents communiquent avec le serveur Wazuh (ports 1514 et 1515) et par lequel le PC hôte accède au dashboard (port 443).

Le réseau host-only et le réseau NAT sont volontairement séparés : le réseau du lab reste isolé d'Internet, seule la carte NAT de chaque VM y a accès.

## Préparation
- Activation de la virtualisation matérielle (VT-x) dans le BIOS.
- Installation de VirtualBox.
- Téléchargement des images : Ubuntu Server 22.04 LTS, Windows 11 Enterprise (évaluation), Kali Linux (VM officielle VirtualBox), ajoutée au jour 5.
- Création de la VM Wazuh Server : Ubuntu 22.04, 5 Go de RAM, 4 CPU, 50 Go de disque dynamique.

## Problème rencontré
L'installateur Ubuntu alloue par défaut environ la moitié du disque au volume logique principal. Corrigé en étendant manuellement le volume `ubuntu-lv` à la taille maximale disponible, pour laisser assez de place aux données que Wazuh allait stocker (index, alertes).

## Ce que j'ai appris
La conception du réseau en amont (schéma, plan d'adressage) évite d'improviser les adresses IP au moment de l'installation de chaque machine, et donne un document de référence pour tout le reste du projet.

## Prochaine étape
Jour 2 : installation de Wazuh en mode all-in-one sur le serveur.
