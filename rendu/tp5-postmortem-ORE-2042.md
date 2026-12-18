# Post-mortem ORE-2042 : split-brain du cluster oreade-ha
## 1. Résumé
Le trafic corosync (udp 5405) entre n1 et n2 a été bloqué par nftables sur n1. Chaque nœud s'est cru seul et a porté la VIP. Rétabli sans redémarrage en supprimant la règle.
## 2. Impact
Redondance perdue, VIP portée par deux nœuds : risque de réponses incohérentes.
## 3. Chronologie (chaque ligne est sourcée)
### Source : chronologie en direct (~/chrono.txt)
- 2026-12-17 16:13:00 : injection, blocage corosync entre n1 et n2.
- 2026-12-17 16:14:52 : constat, chaque nœud voit l'autre OFFLINE, VIP sur les deux.
- 2026-12-17 16:16:53 : diagnostic, ping OK mais udp 5405 bloqué par nftables sur n1.
- 2026-12-17 16:17:00 : correction, suppression de la table nft panne sur n1.
- 2026-12-17 16:18:09 : résolu, 2 nœuds Online, une seule VIP.
### Source : alerts.log (Zabbix)
- 2026-12-17 16:20:28 : PROBLEME Disaster, Split-brain suspecté.
- 2026-12-17 16:20:30 : RESOLU, Split-brain suspecté.
### Source : journalctl -u corosync sur n1
- 16:13:25 : lien KNET vers l'hôte 2 down (« host 2 has no active links »).
- 16:13:25 : token non reçu, nouvelle configuration.
- 16:13:30 : membership à 1 seul membre (n1), n1 reste quorate seul (flag 2Node).
## 4. Cause racine
**Cause déclenchante** : une règle nftables sur n1 bloque udp 5405 (corosync perd le lien).
**Cause racine** : le cluster à 2 nœuds n'a ni fencing ni arbitre de quorum. Un nœud isolé reste quorate et démarre les ressources, donc un simple blocage réseau suffit à créer un split-brain.
**5 pourquoi**
1. Pourquoi deux porteurs de la VIP ? Chaque nœud se croyait seul et avait démarré les ressources.
2. Pourquoi se croyait-il seul ? Corosync ne recevait plus l'autre nœud (lien KNET down), alors que le ping passait.
3. Pourquoi le lien était-il down ? Le port udp 5405 était filtré par nftables.
4. Pourquoi un nœud isolé gardait-il le quorum ? Mode 2 nœuds : chaque nœud reste Quorate seul.
5. Pourquoi n'était-ce pas empêché ? Aucun STONITH ni qdevice, et rien ne surveille le pare-feu ni le lien corosync.
## 5. Détection
Alerte « Split-brain suspecté » à 16:20:28, soit 7 min 28 s après l'injection (16:13:00). Le délai vient de la détection par Zabbix (intervalle des items et de l'évaluation).
## 6. Ce qui a bien fonctionné
Le déclencheur a détecté la panne, la fiche de runbook a donné la bonne piste, aucun redémarrage n'a été nécessaire.
## 7. Actions correctives
1. Technique : configurer le fencing (STONITH) pour éliminer le nœud isolé.
2. Technique : ajouter un arbitre de quorum (qdevice).
3. Technique : alerter sur la perte de lien corosync et sur toute modification des règles nftables.
4. Non technique : ajouter au runbook la vérification du pare-feu (nft list ruleset) et faire relire les fiches par un autre membre de l'équipe chaque trimestre.
## 8. Leçons
Un ping qui répond ne prouve pas que le cluster communique : il faut tester le port corosync. Un cluster à 2 nœuds sans arbitre est vulnérable au split-brain.
