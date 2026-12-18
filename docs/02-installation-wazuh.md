# Jour 2 : installation de Wazuh (all-in-one)

## Objectif
Installer un SIEM Wazuh complet sur une seule machine virtuelle, accessible depuis le PC hôte par un navigateur. Ce serveur centralisera ensuite les logs des machines surveillées (Ubuntu et Windows).

## Configuration de la VM
| Paramètre | Valeur |
|---|---|
| Nom | Wazuh-Server |
| Système | Ubuntu Server 22.04 LTS |
| RAM | 5 Go |
| CPU | 4 |
| Disque | 50 Go (allocation dynamique) |
| Carte 1 | NAT (accès Internet, mises à jour) |
| Carte 2 | Host-only, IP fixe 192.168.56.10/24 |

L'IP fixe est configurée directement pendant l'installation d'Ubuntu. Aucune passerelle ni DNS n'est défini sur la carte du lab, qui reste un réseau isolé.

## Installation
J'ai utilisé l'assistant d'installation officiel de Wazuh (version 4.14), en mode all-in-one :

```bash
curl -sO https://packages.wazuh.com/4.14/wazuh-install.sh && sudo bash ./wazuh-install.sh -a
```

L'installation dure environ 15 minutes. L'assistant installe trois composants sur la même machine :

| Composant | Rôle |
|---|---|
| Wazuh indexer | Stocke et indexe les événements et les alertes |
| Wazuh manager (server) | Reçoit les logs des agents et les analyse avec des règles de détection |
| Wazuh dashboard | Interface web pour consulter les alertes et gérer les agents |

À la fin, l'assistant affiche l'adresse du dashboard et un mot de passe administrateur généré, qui n'est montré qu'une seule fois. Il est conservé hors du dépôt.

## Vérification
1. Les trois services sont actifs (`active (running)`) :

```bash
sudo systemctl status wazuh-indexer wazuh-manager wazuh-dashboard --no-pager
```

![Services actifs](../screenshots/03-services-actifs.png)

2. Le dashboard est accessible en HTTPS depuis le PC hôte à l'adresse `https://192.168.56.10`. Le navigateur affiche un avertissement de certificat, ce qui est normal : le certificat est auto-signé.

![Dashboard Wazuh](../screenshots/02-dashboard-wazuh.png)

## Problèmes rencontrés et solutions

### 1. Le disque n'était utilisé qu'à moitié
L'installateur d'Ubuntu crée par défaut un volume LVM qui n'occupe qu'environ la moitié du disque (23 Go sur 50 Go). Wazuh stocke beaucoup de données (index d'alertes), donc cet espace aurait été vite saturé.
**Solution :** pendant l'installation, j'ai modifié le volume logique `ubuntu-lv` pour qu'il occupe la taille maximale (environ 46 Go).

### 2. Messages `soft lockup` pendant l'installation
Pendant la mise à jour du système, le noyau a affiché des messages `watchdog: BUG: soft lockup`. Ils indiquent que les processeurs virtuels ont été mis en pause par l'hôte, à cause d'un PC surchargé.
**Solution :** fermer les applications inutiles sur le PC hôte et attendre, sans éteindre la VM de force.

### 3. Blocage au démarrage (`Loading essential drivers`)
Un démarrage de la VM est resté figé sur cette étape.
**Solution :** libérer de la RAM sur l'hôte (éteindre les autres VM) et relancer, avec la possibilité de restaurer l'instantané « J2 - Wazuh installé » en dernier recours.

## Bonnes pratiques mises en place
- Un instantané (snapshot) VirtualBox après chaque étape validée (« J1 - Ubuntu propre », « J2 - Wazuh installé »), pour pouvoir revenir en arrière.
- Un réseau host-only séparé du NAT : le réseau du lab reste isolé d'Internet.
- Aucune information sensible (mot de passe, certificats) dans ce dépôt.

## Ce que j'ai appris
Un SIEM comme Wazuh est organisé en trois briques : un indexer qui stocke, un manager qui analyse, un dashboard qui présente. Pour un lab, le mode all-in-one regroupe le tout sur une machine, mais en entreprise on sépare ces composants sur plusieurs serveurs pour la performance et la haute disponibilité. J'ai aussi compris l'importance de dimensionner correctement les ressources (RAM, disque) d'une VM avant de l'installer.

## Prochaine étape
Déploiement des agents Wazuh sur une machine Ubuntu et une machine Windows (jour 3).
