# Contrôle conçu : « Saurez-vous si la sonde elle-même s'arrête ? »

## 1. Question d'exploitation
Si l'agent Zabbix d'un nœud s'arrête, plus aucune donnée n'arrive. Zabbix garde la dernière valeur connue, donc les déclencheurs « Cluster dégradé » et « Split-brain suspecté » restent verts alors que le nœud n'est plus surveillé du tout. Dans un service réparti, c'est le pire cas : la redondance peut se dégrader sans que personne le sache. Une supervision doit signaler sa propre cécité.

## 2. Item et déclencheur
- **Item** : `cluster.nodes.online` sur `n1` et `n2` (via le modèle « Oreade cluster »), type Zabbix agent, entier non signé, intervalle 10 s.
- **Déclencheur** : « Sonde muette sur un noeud », sur l'hôte `Zabbix server`.
- **Expression** : `nodata(/n1/cluster.nodes.online,60s)=1 or nodata(/n2/cluster.nodes.online,60s)=1`
- **Sévérité** : High. Le client n'est pas coupé (donc pas Disaster), mais on perd la visibilité sur la redondance : une panne suivante passerait inaperçue.

## 3. Preuve
Sur `n2`, `systemctl stop zabbix-agent2` : environ 70 s plus tard le problème « Sonde muette sur un noeud » apparaît dans Monitoring → Problems et dans `alerts.log`. Avec `systemctl start zabbix-agent2`, il passe en RESOLVED. Extrait de log : `rendu/projet-controle-preuve.log`. Captures : 4.1 (problème actif) et 4.2 (résolu).

## 4. Risque de faux positif et limitation
- **Faux positif** : une coupure réseau très courte, un redémarrage planifié d'un nœud ou un redémarrage du serveur Zabbix peuvent créer 60 s sans donnée.
- **Limitation** : la fenêtre de 60 s vaut 6 lectures ratées de suite, donc un simple retard isolé ne déclenche rien. Un redémarrage planifié se traite par une période de maintenance Zabbix.
- **Limite restante** : si `adm` (le serveur Zabbix) tombe, personne ne le détecte. Il faudrait une sonde extérieure à adm.
