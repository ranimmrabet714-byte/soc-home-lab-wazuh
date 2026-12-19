# Jour 4 : Sysmon et collecte des logs Windows

## Objectif
Faire remonter dans Wazuh les événements détaillés de la VM Windows (processus lancés, fichiers créés), grâce à Sysmon, pour pouvoir détecter et investiguer des comportements suspects dans les jours suivants.

## Pourquoi Sysmon
Les journaux Windows par défaut disent peu de choses sur ce qui s'exécute. Sysmon (System Monitor, outil Sysinternals) enregistre notamment :
- le lancement de chaque processus, avec sa ligne de commande et son parent (event ID 1) ;
- la création de fichiers (event ID 11).

Ces informations sont indispensables à un analyste SOC pour reconstituer une attaque.

## Configuration
- Machine : Windows-Agent (Windows 11 Enterprise Evaluation), IP 192.168.56.20
- Agent Wazuh : 4.14.11, serveur 192.168.56.10
- Configuration Sysmon : SwiftOnSecurity (`sysmonconfig-export.xml`), qui filtre le bruit

## Installation de Sysmon
Dans PowerShell (administrateur) sur la VM Windows :

```powershell
cd $HOME\Downloads
$u = "https://download.sysinternals.com/files/Sysmon.zip"
Invoke-WebRequest -Uri $u -OutFile Sysmon.zip
Expand-Archive Sysmon.zip -DestinationPath Sysmon
$c = "https://raw.githubusercontent.com/SwiftOnSecurity/sysmon-config/master/sysmonconfig-export.xml"
Invoke-WebRequest -Uri $c -OutFile Sysmon\sysmonconfig-export.xml
cd Sysmon
.\sysmon64.exe -accepteula -i sysmonconfig-export.xml
Get-Service Sysmon64
```

Résultat : le service `Sysmon64` est en état `Running`.

## Connexion à Wazuh
Le bloc suivant est ajouté dans `C:\Program Files (x86)\ossec-agent\ossec.conf`, juste avant la balise `</ossec_config>` :

```xml
<localfile>
  <location>Microsoft-Windows-Sysmon/Operational</location>
  <log_format>eventchannel</log_format>
</localfile>
```

Puis redémarrage du service de l'agent :

```powershell
Restart-Service -Name WazuhSvc
```

## Génération d'événements de test
Commandes lancées sur la VM Windows pour produire des traces :

```powershell
whoami
ipconfig
net user testlab <mot_de_passe_jetable> /add
net user testlab /delete
```

La création puis la suppression d'un compte local est un comportement typique d'un attaquant qui cherche à garder un accès discret.

## Vérification dans Wazuh
Dans Threat Hunting, filtré sur `windows-agent` (agent.id 003) :
- les groupes de règles `sysmon`, `sysmon_eid1_detections` et `sysmon_eid11_detections` apparaissent ;
- les groupes `adduser`, `account_changed` et `win_group_changed` correspondent à la création et à la suppression du compte de test ;
- l'alerte « Powershell was used... » correspond à l'activité PowerShell.

![Alertes Sysmon](../screenshots/05-alertes-sysmon.png)

### Analyse d'un événement : faux positif
Un événement Sysmon (event ID 11, fichier créé) a été examiné en détail :

| Champ | Valeur |
|---|---|
| data.win.system.channel | Microsoft-Windows-Sysmon/Operational |
| data.win.system.eventID | 11 |
| data.win.eventdata.image | C:\WINDOWS\system32\MRT.exe |
| data.win.eventdata.targetFilename | ...\MRT\...\MPENGINE.DLL |
| data.win.eventdata.user | NT AUTHORITY\SYSTEM |

`MRT.exe` est l'outil de suppression de logiciels malveillants de Microsoft, lancé par Windows Update. Cette alerte correspond très probablement à une activité légitime (faux positif). Distinguer ce type de bruit des vraies menaces est une tâche courante d'un analyste SOC.

![Détail d'un événement Sysmon](../screenshots/06-detail-evenement-sysmon.png)

## Problèmes rencontrés et solutions

1. **Service de l'agent Wazuh absent.** `Get-Service *wazuh*` ne renvoyait rien alors que le dossier `ossec-agent` existait. Une relance de l'installation indiquait « reconfigured » (Windows considérait l'agent comme déjà installé). Solution : désinstaller avec `msiexec /x`, supprimer le dossier `C:\Program Files (x86)\ossec-agent`, réinstaller avec la commande du dashboard, puis démarrer `WazuhSvc`. L'ancien enregistrement (ID 002) a été remplacé par un nouvel agent (ID 003).
2. **Erreurs de saisie dans PowerShell** (espaces, tirets, clavier). Solution : passer par des variables (`$u`, `$c`) et vérifier que le clavier de la VM est en FRA.
3. **Événements Sysmon invisibles dans le dashboard.** Un filtre `NOT rule.groups: sysmon` avait été ajouté par erreur en cliquant sur un graphique. Solution : supprimer la pastille de filtre sous la barre de recherche.
4. **Recherche `commandLine: *net*user*` sans résultat.** Les recherches avec joker sont sensibles au format du champ ; une recherche par groupe de règles (`rule.groups: adduser`) fonctionne mieux.

## Ce que j'ai appris
[À reformuler avec tes mots : 2 ou 3 phrases. Pistes : à quoi sert Sysmon par rapport aux journaux Windows par défaut ; pourquoi un événement qui déclenche une alerte n'est pas forcément une attaque ; comment un filtre peut masquer des données dans un dashboard.]

## Prochaine étape
Simulation d'attaques depuis Kali (scan nmap, brute force SSH) et tests Atomic Red Team sur Windows, avec relevé des alertes et du mapping MITRE ATT&CK.
