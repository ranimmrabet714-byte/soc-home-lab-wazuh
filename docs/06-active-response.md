# Jour 6 : règle personnalisée et réponse automatique (Active Response)

## Objectif
Passer de la simple détection à une réaction automatique : écrire une règle adaptée à un comportement précis observé dans le lab, puis configurer Wazuh pour bloquer automatiquement une attaque en cours.

## Partie 1 : règle personnalisée

### Scénario ciblé
Détecter la création puis la suppression rapide d'un compte utilisateur Windows (`testlab`, reproduite au jour 4) : une technique classique de nettoyage de traces après une intrusion.

### Règle ajoutée dans `/var/ossec/etc/rules/local_rules.xml`
```xml
<rule id="100100" level="12">
  <if_sid>60111</if_sid>
  <match>testlab</match>
  <description>Compte utilisateur suspect créé puis potentiellement supprimé (nettoyage de traces)</description>
  <mitre>
    <id>T1070.004</id>
  </mitre>
  <group>windows,account_manipulation,</group>
</rule>
```
`if_sid` a été ajusté après un premier essai infructueux (ID 18154 ne correspondait pas), en s'appuyant sur la règle par défaut (60111) qui avait réellement détecté l'événement.

### Validation
```
sudo /var/ossec/bin/wazuh-logtest
sudo systemctl restart wazuh-manager
```
Puis reproduction du scénario sur Windows-Agent et recherche de l'alerte (`rule.id: 100100`) dans le dashboard.

![Règle personnalisée déclenchée](../screenshots/11-regle-personnalisee.png)

## Partie 2 : Active Response (blocage automatique)

### Configuration dans `/var/ossec/etc/ossec.conf` (serveur)
```xml
<command>
  <name>firewall-drop</name>
  <executable>firewall-drop</executable>
  <timeout_allowed>yes</timeout_allowed>
</command>

<active-response>
  <command>firewall-drop</command>
  <location>local</location>
  <rules_id>5712</rules_id>
  <timeout>600</timeout>
</active-response>
```
Le nom de l'exécutable a dû être corrigé : sur cette version de Wazuh, le script s'appelle `firewall-drop` (sans l'extension `.sh`).

### Test
Relance de l'attaque brute force depuis Kali (`hydra`). Après dépassement du seuil d'échecs, le script `firewall-drop` s'est déclenché automatiquement et a ajouté des règles `iptables DROP` contre l'IP source, confirmées par :
```
sudo iptables -L -n | grep 192.168.56.104
```

![Blocage automatique de l'IP attaquante](../screenshots/12-active-response-blocage.png)

## Ce que j'ai appris
Une règle personnalisée doit souvent s'appuyer sur un ID de règle existant déjà validé en pratique, plutôt que sur un ID choisi au hasard dans la documentation. L'Active Response transforme une simple alerte en une vraie action défensive, sans intervention humaine, ce qui réduit le temps de réaction face à une attaque en cours.

## Prochaine étape
Jour 7 : investigation complète de l'incident et rédaction du rapport final.
