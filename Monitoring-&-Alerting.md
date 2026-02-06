## Solution de supervision : 

Nous avons choisi **Zabbix** comme solution de monitoring centralisé pour assurer une surveillance proactive et en temps réel de l'ensemble des équipements et services de notre infrastructure.

<img src="https://upload.wikimedia.org/wikipedia/commons/6/6f/Zabbix_logo.svg" width="600">

### Architecture retenue

Zabbix sera déployé selon une architecture client-serveur classique avec les composants suivants :

- **Serveur Zabbix** sera installé sur une **VM dédiée** (`monit-zabbix-ephecd-01`, VLAN 60 - 10.0.60.61) équipée de ressources suffisantes . Le serveur Zabbix assure la collecte des métriques, leur stockage en base MySQL/PostgreSQL et la génération des alertes.

- **Interface web Zabbix** accessible via le navigateur sur l'adresse `http://10.0.60.61/zabbix`, permettant la configuration des templates, la consultation des graphiques, la gestion des actions d'alerte et la supervision en temps réel de l'infrastructure.

- **Agents Zabbix** seront déployés sur **tous les serveurs physiques et virtuels** de l'infrastructure :
  * Hyperviseurs Proxmox (VLAN MGM 90)
  * Contrôleurs de domaine (VLAN AD 70)
  * Serveurs web et applications (VLAN DMZ 80)
  * Serveurs de monitoring complémentaires (VLAN MONIT 60)

### Objets de supervision

Zabbix collectera et supervisera les métriques suivantes :

**Métriques système** :
- Utilisation CPU, mémoire, disque, swap
- Charge système et nombre de processus
- Espace disque et inodes disponibles

**Métriques réseau** :
- Interfaces réseau (trafic in/out, erreurs, paquets)
- Latence ICMP vers équipements critiques
- Disponibilité des services réseau (HTTP, HTTPS, SSH, etc.)

**Services applicatifs** :
- État des services critiques (Apache, Nginx, MySQL, etc.)
- Temps de réponse applicatifs
- Nombre de connexions actives

**Spécificités infrastructure** :
- Métriques Proxmox (VMs, stockage ZFS, tâches)
- Réplication Active Directory
- Santé des services DNS/DHCP

<img alt="zbbix1" src="https://github.com/user-attachments/assets/e743ab2d-6b40-48a9-9ec6-e34249ae0bb3" />

<img alt="zabbix2" src="https://github.com/user-attachments/assets/9c9fe8c1-0285-420d-975c-80cdce2f98f2" />

<img alt="zabbix3" src="https://github.com/user-attachments/assets/aef20a6e-9987-47cf-99bf-cd0f022ec9c4" />

### Objectifs fonctionnels

Cette solution de monitoring nous permettra de :

- **Superviser en temps réel** l'état de tous les équipements
- **Détecter proactivement** les baisses de performance avant impact utilisateur
- **Recevoir des alertes immédiates** par email, Slack ou SMS en cas d'incident critique
- **Analyser les tendances historiques** sur des périodes de plusieurs mois
- **Automatiser la découverte** des nouveaux équipements (Low Level Discovery)
- **Inventorier automatiquement** la configuration matérielle/logicielle

### Avantages de cette solution

- **Support multi-plateforme** : Agents natifs Linux/Windows, SNMP pour équipements réseau
- **Templates prêts à l'emploi** : Bibliothèque de 1000+ templates officiels
- **Flexibilité des triggers** : seuils adaptatifs, expressions mathématiques complexes
- **Escalades intelligentes** : gestion des alertes avec escalade et acknowledge
- **API REST complète** : intégration avec outils d'automatisation
- **Dashboarding riche** : graphiques, cartes réseau, SLA computation
