
## 2. `enabled` de l'agent Zabbix vs `enabled` de nginx
`enabled` dit à systemd si le service démarre tout seul au boot.
- **Agent Zabbix (`enabled: true`)** : l'agent doit tourner en permanence sur chaque nœud, y compris juste après un reboot, pour que la supervision voie le nœud. C'est systemd qui le gère seul.
- **nginx (`enabled: false`)** : c'est Pacemaker qui pilote nginx (ressource `oreade_nginx`) et qui décide sur quel nœud il tourne, avec la VIP. Si systemd le lançait aussi au boot, nginx démarrerait hors du contrôle du cluster, sur les deux nœuds, et le cluster ne pourrait plus savoir ni arrêter proprement ce qui tourne.
