# Jour 4 : Sysmon et collecte des logs Windows dans Wazuh

## Objectif
Faire remonter dans Wazuh les événements détaillés de la machine Windows (processus lancés, connexions réseau), nécessaires pour détecter les attaques simulées des prochains jours.

## Installation de Sysmon
```powershell
cd $HOME\Downloads
Invoke-WebRequest -Uri https://download.sysinternals.com/files/Sysmon.zip -OutFile Sysmon.zip
Expand-Archive Sysmon.zip -DestinationPath Sysmon
$c = "https://raw.githubusercontent.com/SwiftOnSecurity/sysmon-config/master/sysmonconfig-export.xml"
Invoke-WebRequest -Uri $c -OutFile Sysmon\sysmonconfig-export.xml
cd Sysmon
.\sysmon64.exe -accepteula -i sysmonconfig-export.xml
```
Configuration de référence SwiftOnSecurity, qui filtre le bruit. Service `Sysmon64` à l'état `Running`.

![Sysmon dans l'Observateur d'événements](../screenshots/05-sysmon-event-viewer.png)

## Connexion de Sysmon à l'agent Wazuh
Dans `C:\Program Files (x86)\ossec-agent\ossec.conf`, ajout avant `</ossec_config>` :
```xml
<localfile>
  <location>Microsoft-Windows-Sysmon/Operational</location>
  <log_format>eventchannel</log_format>
</localfile>
```
Puis redémarrage du service agent (`net stop WazuhSvc` / `net start WazuhSvc`).

## Génération d'événements de test
```
whoami
ipconfig
net user testlab Test1234! /add
net user testlab /delete
```

## Résultat dans Wazuh
![Événements Sysmon dans le dashboard](../screenshots/06-alertes-sysmon.png)

## Problèmes rencontrés et solutions
1. **Erreur de syntaxe XML dans `ossec.conf`** (`check-all` au lieu de `check_all`, balise `<directories>` non fermée), détectée via `ERROR: (1226): Error reading XML file`. Corrigée en comparant chaque balise à sa syntaxe attendue.
2. **Mauvais nom de service Wazuh** supposé au départ : confirmé avec `Get-Service *wazuh*` (le vrai nom était `WazuhSvc`).
3. **Agent déconnecté sans service actif** après une période d'inactivité : réinstallation de l'agent via la commande générée par le dashboard.
4. **Retour dans l'installateur Windows** au redémarrage (ISO encore montée) : retrait du disque virtuel dans Configuration > Stockage.

## Ce que j'ai appris
Un agent qui apparaît dans le dashboard n'est pas forcément un agent qui fonctionne : il faut vérifier son état et le service sur la machine. Pour diagnostiquer, lire les journaux (`ossec.log`) plutôt que supposer.

## Prochaine étape
Jour 5 : simuler des attaques depuis Kali et retrouver les alertes correspondantes, avec leur mapping MITRE ATT&CK.
