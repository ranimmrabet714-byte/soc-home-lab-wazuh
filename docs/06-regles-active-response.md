# Jour 6 : règle personnalisée et Active Response

## Objectif
Passer de la simple détection à une réaction automatique : écrire une règle Wazuh adaptée à un comportement précis observé dans le lab, puis configurer un blocage automatique de l'IP d'un attaquant en brute force SSH.

## Partie 1 : règle personnalisée

### Objectif
Détecter spécifiquement la création puis la suppression rapide d'un compte utilisateur (comportement observé au jour 4 avec `net user testlab /add` puis `/delete`), un indicateur classique de nettoyage de traces après une intrusion.

### Règle ajoutée
Dans `/var/ossec/etc/rules/local_rules.xml` sur Wazuh-Server :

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

- `id="100100"` : identifiant personnalisé (la plage 100000+ est réservée aux règles locales, pour ne jamais entrer en conflit avec les règles officielles de Wazuh).
- `if_sid="60111"` : s'appuie sur la règle Wazuh existante « User account disabled or deleted ».
- `mitre` : associe la règle à la technique T1070.004 (Indicator Removal).

### Validation
Test de syntaxe avec `wazuh-logtest`, puis redémarrage du service :

```bash
sudo systemctl restart wazuh-manager
```

Reproduction de l'action sur `windows-agent` (`net user testlab ... /add` puis `/delete`), puis vérification dans le dashboard avec la recherche `rule.id: 100100`.

![Règle personnalisée déclenchée](../screenshots/10-regle-personnalisee.png)

## Partie 2 : Active Response (blocage automatique)

### Objectif
Que Wazuh bloque automatiquement, sans intervention humaine, l'adresse IP d'une machine qui tente un brute force SSH sur `ubuntu-agent`.

### Configuration
Dans `/var/ossec/etc/ossec.conf` sur Wazuh-Server :

```xml
<command>
  <name>firewall-drop</name>
  <executable>firewall-drop</executable>
  <timeout_allowed>yes</timeout_allowed>
</command>

<active-response>
  <command>firewall-drop</command>
  <location>local</location>
  <rules_id>40111</rules_id>
  <timeout>600</timeout>
</active-response>
```

- `rules_id="40111"` : règle Wazuh « Multiple authentication failures » (niveau 10), celle qui s'est effectivement déclenchée lors du brute force du jour 5.
- `timeout="600"` : l'IP reste bloquée 10 minutes, puis se débloque automatiquement.
- Le script `firewall-drop` (sur l'agent Ubuntu, dans `/var/ossec/active-response/bin/`) ajoute une règle `iptables DROP` pour l'IP concernée.

### Test
Relance d'une attaque hydra depuis Kali (`192.168.56.104`) contre Ubuntu-Agent. Après plusieurs échecs d'authentification, vérification sur Ubuntu-Agent :

```bash
sudo tail -n 20 /var/ossec/logs/active-responses.log
sudo iptables -L -n | grep 192.168.56.104
```

Résultat : deux règles `DROP` pour `192.168.56.104` sont ajoutées automatiquement au pare-feu, confirmées par le journal `active-response/bin/firewall-drop: Ended`.

![Active Response : blocage automatique de l'IP attaquante](../screenshots/11-active-response-blocage.png)

## Problèmes rencontrés et solutions

1. **Erreurs de syntaxe XML dans `local_rules.xml`** : une balise d'ouverture `<rule>` tapée sans le `<`, et un `>` en trop après `</description>`. Corrigées en relisant la section ligne par ligne, puis validées avec `wazuh-logtest` avant tout redémarrage de service.
2. **Script `firewall-drop.sh` introuvable.** Le chemin attendu (`/var/ossec/active-response/bin/firewall-drop.sh`) renvoyait « No such file or directory ». Une recherche (`sudo find / -name "firewall-drop*"`) a montré que le fichier existe sans l'extension `.sh` sur cette version de Wazuh. Correction de la balise `<executable>` dans `ossec.conf`.
3. **Active Response configuré mais jamais déclenché.** Le premier test avec `<rules_id>5712</rules_id>` ne donnait rien dans `active-responses.log`, alors que l'attaque générait bien des alertes. En ouvrant le détail d'une alerte dans le dashboard, le véritable identifiant de la règle « Multiple authentication failures » s'est révélé être `40111`, pas `5712`. Après correction, le blocage a fonctionné au test suivant.

## Ce que j'ai appris

Écrire une règle Wazuh m'a appris qu'il ne suffit pas de deviner un identifiant de règle (`rules_id`) : il faut aller vérifier dans le dashboard quel `rule.id` s'est réellement déclenché, sinon l'Active Response reste configuré mais inactif, sans qu'aucune erreur visible ne le signale. C'est exactement ce qui s'est passé avec `5712` au lieu de `40111`.

J'ai aussi compris la différence entre une règle de détection et une Active Response : la première se contente d'alerter un analyste, la seconde agit directement sur le système (ici, en ajoutant une règle de pare-feu) sans attendre d'intervention humaine. C'est ce qui transforme un SIEM passif en un outil capable de réagir en quelques secondes à une attaque en cours.

Enfin, le `timeout` de 600 secondes m'a fait réaliser qu'un blocage automatique ne doit pas être permanent par défaut : une IP peut être bloquée à tort (erreur de frappe répétée d'un utilisateur légitime, par exemple), donc un débrayage automatique évite de transformer une fausse alerte en blocage durable.

## Prochaine étape
Jour 7 : choix d'un scénario d'incident, rédaction de l'investigation complète (timeline, IOC, mapping MITRE, recommandations), finalisation du dépôt GitHub (README, structure, nettoyage).
