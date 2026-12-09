![Plateforme de supervision centralisée](https://repository-images.githubusercontent.com/1159632070/a748466e-6bcf-46c7-ad85-6f7b020cffee)

# Supervision centralisée

Prometheus et Grafana pour surveiller les quinze serveurs de la refonte Ouzbek Global (12 Linux, 3 Windows), avec alertes, accès par rôles et un serveur de supervision lui-même durci.

**Rapport en ligne :** https://sugira-yannick.github.io/Plateforme-de-Supervision-Centralisee/

## Architecture

```text
ZONE SRV  172.16.11.0/27
  ├── SRV-PROMETHEUS  172.16.11.11   Prometheus :9090 · Grafana (HTTPS)
  ├── 12 serveurs Linux    node_exporter :9100
  └──  3 serveurs Windows  windows_exporter (dont le PDC 172.16.11.1)
ZONE LAN  172.16.10.0/24
  └── consultation des tableaux de bord
```

![Architecture](Images/ARCHITECTURE_R%C3%89SEAU_SIMPLIFIE.png)

## Choix techniques

| Besoin | Retenu | Écarté |
|---|---|---|
| Collecte | Prometheus, modèle à labels | Zabbix (moins souple), Nagios (vieillissant), Datadog (coût) |
| Visualisation | Grafana, datasources provisionnées | |
| Segmentation | deux zones de niveau 3 | VLAN (hyperviseur de type 2), réseau plat |

## Sécurisation du serveur

| Mesure | Détail |
|---|---|
| Comptes | RBAC Grafana, groupes admin / user-mgmt / pwd-reset / auditor / monitoring |
| Accès | mots de passe 12 caractères, MFA sur SSH |
| Flux | nftables `policy drop`, chaque port ouvert à une seule zone source |
| Chiffrement | HTTPS sur Grafana, TLS vers les exporters |
| Noyau | paramètres sysctl, modules inutiles blacklistés |
| Légal | bannières de connexion |
| Contrôle | Lynis 98/100 |

## Validation

| | |
|---|---|
| ![Cibles Prometheus](Images/Capture02_Targets_Prometheus.png) | ![Grafana](Images/Capture05_Dashboards_Grafana.png) |
| Cibles Prometheus en état UP | Tableaux de bord Grafana |
| ![nftables](Images/Capture09_nftables_Rules.png) | ![Lynis](Images/Capture12_Lynis_Report.png) |
| Règles nftables | Audit Lynis |

## Contenu du dépôt

```text
index.html   rapport d'architecture et de sécurisation
Images/      captures de configuration et de validation
```

Fait partie de la [refonte du SI Ouzbek Global](https://github.com/Sugira-Yannick/REFONTE-ET-SECURISATION-DU-SYSTEME-D-INFORMATION).

## Licence

Documentation sous licence [CC BY-NC-SA 4.0](LICENSE).
