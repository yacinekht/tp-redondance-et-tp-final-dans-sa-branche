# Runbook d'astreinte OréadeTrack
Lab : VIP 192.168.56.100, nœuds n1 (.11) et n2 (.12), supervision Zabbix sur adm (.10:8080).

## Alerte : VIP indisponible — sévérité Disaster
**Ce que ça veut dire** : le site ne répond plus à l'adresse que voient les clients.
**Impact client probable** : service coupé.
**Premières vérifications** (dans l'ordre) :
1. Client, depuis adm : `curl -s -m 3 http://192.168.56.100/health` → `ok`.
2. Ressource cluster, sur n1 : `pcs status` → 2 nœuds Online, groupe `oreade_web` Started.
3. Porteur de la VIP, sur n1 et n2 : `ip -4 -br a | grep 192.168.56.100` → exactement un nœud la porte.
4. Service local, sur le nœud porteur : `systemctl is-active nginx && curl -s localhost/health` → `active` et `ok`.
5. Journal : `journalctl -u pacemaker -n 30 --no-pager` → pas d'erreur répétée.
**Actions autorisées** sans escalade : `pcs resource cleanup oreade_web` si la ressource est Failed ; `pcs resource enable oreade_web` si elle a été désactivée.
**À ne surtout pas faire** : redémarrer une VM, lancer `systemctl restart nginx` à la main (c'est le cluster qui le pilote), `pcs cluster stop --all`.
**Escalade** : responsable d'astreinte niveau 2 si le service n'est pas rétabli après 15 minutes, tout de suite si les deux nœuds portent la VIP.

## Alerte : Cluster dégradé — sévérité High
**Ce que ça veut dire** : un des deux nœuds n'est plus dans le cluster, il n'y a plus de secours.
**Impact client probable** : aucun pour l'instant (dégradé : une 2ᵉ panne coupera le service).
**Premières vérifications** (dans l'ordre) :
1. Appartenance, sur le nœud restant : `pcs status` → `Online: [ n1 n2 ]`.
2. Quorum : `corosync-quorumtool -s` → `Quorate: Yes`.
3. Réseau : `ping -c 2 192.168.56.12` (ou `.11` depuis n2) → réponses.
4. Service local, sur le nœud absent : `systemctl is-active corosync pacemaker` → `active` pour les deux.
**Actions autorisées** sans escalade : sur le nœud absent, `pcs cluster start` si corosync ou pacemaker sont arrêtés.
**À ne surtout pas faire** : `pcs cluster stop` sur le nœud qui reste (il coupe le site), redémarrer une VM.
**Escalade** : responsable d'astreinte niveau 2 si le nœud n'est pas revenu après 30 minutes.

## Alerte : Split-brain suspecté — sévérité Disaster
**Ce que ça veut dire** : le nombre de nœuds qui portent la VIP n'est pas 1 (2 = chacun se croit maître ; 0 = personne ne sert le site).
**Impact client probable** : données incohérentes si 2 porteurs ; service coupé si 0.
**Premières vérifications** (dans l'ordre) :
1. Porteurs, sur n1 puis n2 : `ip -4 -br a | grep 192.168.56.100` → un seul nœud.
2. Cluster, sur chaque nœud : `pcs status` → chacun voit les 2 nœuds Online. S'il se voit seul, le réseau entre nœuds est coupé.
3. Quorum, sur chaque nœud : `corosync-quorumtool -s` → `Quorate: Yes` avec 2 nœuds.
4. Réseau, de n1 vers n2 : `ping -c 2 192.168.56.12` → réponses.
5. Pare-feu, sur chaque nœud : `nft list ruleset` → aucune règle drop sur udp 5405.
**Actions autorisées** sans escalade : lire et noter l'état (heure, sorties) ; si le total est 0, suivre la fiche « VIP indisponible ».
**À ne surtout pas faire** : retirer la VIP à la main, redémarrer une VM, relancer le cluster sans avoir compris la cause, laisser des écritures continuer.
**Escalade** : immédiate au responsable d'astreinte niveau 2 si les deux nœuds portent la VIP.

## Alerte : Sonde muette sur un noeud — sévérité High
**Ce que ça veut dire** : Zabbix ne reçoit plus de données d'un nœud : l'agent est arrêté ou injoignable, donc les autres alertes sur ce nœud ne sont plus fiables.
**Impact client probable** : aucun direct (supervision aveugle).
**Premières vérifications** (dans l'ordre) :
1. Client, depuis adm : `curl -s -m 3 http://192.168.56.100/health` → `ok` (le service marche-t-il quand même ?).
2. Sonde, depuis adm : `zabbix_get -s 192.168.56.11 -k agent.ping` (puis `.12`) → `1`.
3. Réseau : `ping -c 2 192.168.56.11` (puis `.12`) → réponses.
4. Service local, sur le nœud muet : `systemctl is-active zabbix-agent2` → `active`.
5. Journal : `journalctl -u zabbix-agent2 -n 20 --no-pager` → pas d'erreur.
**Actions autorisées** sans escalade : `systemctl start zabbix-agent2` sur le nœud muet.
**À ne surtout pas faire** : désactiver l'alerte pour la faire taire, redémarrer une VM.
**Escalade** : responsable d'astreinte niveau 2 si la sonde reste muette après 1 heure, ou si le nœud ne répond plus au ping.
