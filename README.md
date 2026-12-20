# Hybrid SOC Home Lab — Security Monitoring and Incident Investigation with Wazuh

Laboratoire de sécurité personnel reproduisant le fonctionnement d'un SOC (Security Operations Center) : collecte de logs, détection, réponse automatisée et investigation d'incident, sur une infrastructure hybride Windows + Linux.

## Objectif

Une entreprise ne peut pas empêcher toutes les attaques, mais elle peut les **voir à temps**. Ce projet met en place un SIEM (Wazuh) pour :
1. **Collecter** les logs de plusieurs machines au même endroit.
2. **Détecter** automatiquement les comportements suspects (règles par défaut, règles personnalisées, framework MITRE ATT&CK).
3. **Réagir** automatiquement à une attaque (blocage d'IP).
4. **Investiguer** un incident et produire un rapport exploitable.

## Architecture

```
                 INTERNET
                    │
            PC hôte (Windows 11 + VirtualBox)
                    │
     ┌──────────────┴──────────────────────────┐
     │   Réseau Host-only 192.168.56.0/24      │
     │   (réseau du lab, isolé d'Internet)     │
     └──┬─────────────┬─────────────┬───────┬──┘
        │             │             │       │
   Wazuh Server   Windows 11     Ubuntu    Kali
   192.168.56.10  192.168.56.20  .30       .104 (DHCP)
   (SIEM)         (agent+Sysmon) (agent)   (attaquant)
```

Chaque VM dispose en plus d'une carte NAT, séparée du réseau du lab, pour l'accès Internet (installations, mises à jour).

![Schéma d'architecture](architecture-lab.png)

## Stack technique

| Composant | Rôle |
|---|---|
| **Wazuh 4.14** (indexer, manager, dashboard) | SIEM : collecte, analyse, visualisation |
| **Ubuntu Server 22.04** | Machine surveillée (agent Linux) |
| **Windows 11 Enterprise** | Machine surveillée (agent Windows) |
| **Sysmon** (config SwiftOnSecurity) | Journalisation détaillée des processus Windows |
| **Kali Linux** | Machine attaquante (nmap, Hydra) |
| **VirtualBox** | Virtualisation de l'ensemble du lab |

## Résultats clés

- **146 alertes** générées lors d'une simulation de brute force SSH (Hydra), classées automatiquement sous la technique MITRE **T1110 (Brute Force)** et **T1021.004 (Lateral Movement)**.
- **Blocage automatique** de l'IP attaquante via une règle d'Active Response (`firewall-drop` + `iptables`), sans intervention humaine.
- **Règle de détection personnalisée** (niveau 12) écrite pour repérer la création puis suppression rapide d'un compte utilisateur, technique classique de nettoyage de traces (T1070.004).
- **File Integrity Monitoring (FIM)** actif en temps réel, détection confirmée d'une modification de fichier (T1565.001).
- Couverture de **9 techniques MITRE ATT&CK** différentes observées et documentées sur l'ensemble du projet.

## Documentation détaillée

| Jour | Contenu | Lien |
|---|---|---|
| 1 | Préparation, architecture, VM Wazuh Server | [docs/01-architecture.md](docs/01-architecture.md) |
| 2 | Installation de Wazuh (all-in-one) | [docs/02-installation-wazuh.md](docs/02-installation-wazuh.md) |
| 3 | Déploiement des agents (Ubuntu + Windows) | [docs/03-agents.md](docs/03-agents.md) |
| 4 | Sysmon et collecte des logs Windows | [docs/04-sysmon.md](docs/04-sysmon.md) |
| 5 | Attaques simulées depuis Kali et détection | [docs/05-attaques-simulees.md](docs/05-attaques-simulees.md) |
| 6 | Règle personnalisée + Active Response | [docs/06-active-response.md](docs/06-active-response.md) |
| 7 | **Rapport d'investigation complet** | [docs/07-incident-report.md](docs/07-incident-report.md) |

## Ce que j'ai appris

Ce projet m'a permis de comprendre concrètement l'architecture d'un SIEM (indexer / manager / dashboard), la différence entre détection par défaut et règles personnalisées, le fonctionnement d'une réponse automatisée, et surtout la compétence de **triage** : distinguer une vraie attaque du bruit généré par l'activité normale d'un système (environ la moitié des alertes de ce lab provenait d'opérations légitimes, pas d'attaques).

## Limites et améliorations futures

- Alerting en temps réel (email/Slack) non mis en place.
- Fail2ban ou blocage persistant non testé (l'Active Response actuelle expire après 10 minutes).
- Le pare-feu Windows bloque les scans de reconnaissance sans générer de log exploitable : une configuration d'audit plus poussée serait utile.

## Auteur

Ranim Mrabet — Étudiante en Réseaux et Télécommunications (INSAT), CCNA certifiée.
[github.com/ranimmrabet714-byte](https://github.com/ranimmrabet714-byte)
