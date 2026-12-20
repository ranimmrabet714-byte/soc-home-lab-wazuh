# Rapport d'investigation : Brute Force SSH sur Ubuntu-Agent

## Résumé exécutif
Le 19 décembre 2026, une attaque par force brute contre le service SSH de la machine `Ubuntu-Agent` (192.168.56.30) a été détectée par le SIEM Wazuh. L'attaque, lancée depuis une machine simulant un poste attaquant (Kali Linux, 192.168.56.104), a généré 146 alertes en quelques minutes. Une réponse automatique (Active Response) a bloqué l'adresse IP source via le pare-feu de la machine cible, sans intervention humaine.

En parallèle, une activité suspecte de création/suppression de compte a été détectée sur `Windows-Agent` (192.168.56.20), ainsi qu'une modification de fichier détectée par la surveillance d'intégrité (FIM).

## Portée de l'investigation
| Élément | Valeur |
|---|---|
| Machine ciblée (SSH) | Ubuntu-Agent — 192.168.56.30 |
| Machine ciblée (comptes) | Windows-Agent — 192.168.56.20 |
| Source de l'attaque | Kali Linux — 192.168.56.104 |
| Compte visé (SSH) | ranim |
| Période observée | 18-19 décembre 2026 |
| Outil de détection | Wazuh 4.14.11 (SIEM) |

## Timeline de l'incident

| Heure (approx.) | Événement | Source |
|---|---|---|
| J-1 | Reconnaissance : scan de ports (`nmap -sV`) contre Windows-Agent, bloqué silencieusement par le pare-feu Windows | Kali |
| J-1 | Scan de ports contre Ubuntu-Agent, port 22 (SSH) identifié ouvert | Kali |
| 22:31:48 | Premier échec d'authentification SSH détecté (règle 5760, niveau 5) | Wazuh / Ubuntu-Agent |
| 22:31:52 | Répétition rapide des échecs, dépassement du seuil (règle 5758, "Maximum authentication attempts exceeded", niveau 8) | Wazuh |
| 22:31:54 - 22:31:56 | Alerte "Multiple authentication failures" (règle 40111, niveau 10) et "brute force trying to get access to the system" (règle 5763, niveau 10) | Wazuh |
| ~22:32 | Déclenchement de l'Active Response : exécution du script `firewall-drop` | Wazuh manager → Ubuntu-Agent |
| ~22:33 | Confirmation du blocage : règles `iptables DROP` actives contre 192.168.56.104 | Ubuntu-Agent |
| 23:55 | Sur Windows-Agent : création puis suppression rapide d'un compte utilisateur (`testlab`), détectée par une règle personnalisée (ID 100100, niveau 12) | Wazuh / Windows-Agent |
| En continu | Alertes FIM : modification de fichier détectée sur le bureau de l'utilisateur (règle 550, niveau 7) | Wazuh / Windows-Agent |

## Indicateurs de compromission (IOC)
- **Adresse IP attaquante :** 192.168.56.104
- **Compte ciblé :** ranim (sur Ubuntu-Agent)
- **Signature comportementale :** volume anormalement élevé d'échecs d'authentification SSH en quelques secondes depuis une même source
- **Compte suspect créé/supprimé rapidement :** `testlab` (Windows-Agent)
- **Règles Wazuh déclenchées :** 2502, 5712, 5758, 5760, 5763, 40111 (brute force SSH) ; 100100 (règle personnalisée, manipulation de compte) ; 550 (FIM)

## Mapping MITRE ATT&CK observé durant le projet

| Technique | Tactique | Contexte observé |
|---|---|---|
| T1046 | Discovery | Scan de ports (nmap) contre les deux agents |
| T1110 / T1110.001 | Credential Access | Brute force SSH via Hydra contre Ubuntu-Agent |
| T1021.004 | Lateral Movement | Connexions SSH répétées, signature de mouvement latéral potentiel |
| T1070.004 | Defense Evasion | Suppression de fichiers/dossiers via PowerShell ; création/suppression rapide d'un compte |
| T1059.001 | Execution | Commandes PowerShell exécutées sur Windows-Agent |
| T1105 | Command and Control | Processus PowerShell créant un exécutable dans le dossier racine Windows (à surveiller, possible faux positif lié à l'installation de Sysmon) |
| T1565.001 | Impact | Modification de fichier détectée par le FIM |
| T1484 | Defense Evasion / Privilege Escalation | Modification de groupes d'utilisateurs Windows |
| T1087 | Discovery | Commandes de reconnaissance locale (`whoami`, `net user`) |

## Analyse et triage
Sur 466 alertes au total relevées sur la période (211 de sévérité moyenne, 255 de sévérité faible, aucune critique ni haute), une part importante correspond à de l'**activité légitime** générée par l'installation de Sysmon et les opérations normales de Windows (par exemple, les alertes "Possible DLL search order hijack" liées au chargement de bibliothèques système). Ce triage est une étape essentielle du travail d'un analyste SOC : toutes les alertes ne signalent pas une vraie attaque, mais chacune doit être examinée avant d'être écartée.

L'attaque SSH, en revanche, constitue un événement clairement anormal : un volume et une vitesse d'échecs d'authentification incompatibles avec un usage humain normal, provenant d'une seule source, avec une escalade progressive des niveaux d'alerte (5 → 8 → 10).

## Réponse automatique mise en place
Une règle d'Active Response a été configurée sur le serveur Wazuh pour déclencher le script `firewall-drop` dès qu'une alerte de brute force SSH (règle 5712) se produit. Résultat confirmé : blocage de l'IP source via `iptables` sur la machine ciblée, sans action manuelle, avec une durée de blocage de 600 secondes.

## Recommandations
1. **Authentification par clé SSH** plutôt que par mot de passe, pour rendre le brute force inefficace par principe.
2. **Fail2ban ou équivalent** en complément d'Active Response, pour des blocages plus longs ou permanents en cas de récidive.
3. **Segmentation réseau** : limiter l'accès SSH aux seules machines qui en ont besoin, via des règles de pare-feu plus strictes.
4. **Audit du pare-feu Windows** : activer la journalisation des connexions bloquées, pour avoir une visibilité sur les tentatives de scan, actuellement silencieuses.
5. **Revue périodique des règles bruyantes** (comme les alertes DLL liées à Sysmon) pour réduire le bruit et affiner la détection.
6. **Alerting en temps réel** (email/Slack) sur les règles de niveau 10 et plus, pour une réaction humaine rapide en complément de l'Active Response.

## Conclusion
Ce laboratoire démontre le cycle complet d'un SOC : collecte de logs (agents + Sysmon), détection (règles par défaut et personnalisées), réponse automatisée (Active Response) et investigation (ce rapport). L'exercice a permis de observer concrètement comment une attaque se traduit en données exploitables dans un SIEM, et comment construire une réponse technique proportionnée.
