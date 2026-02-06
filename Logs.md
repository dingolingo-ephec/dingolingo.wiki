## Solution de centralisation des logs : 

Nous avons opté pour **Grafana Loki** comme solution de centralisation des logs afin de conserver une trace complète et consultable de tous les événements se déroulant sur notre infrastructure.

<img src="https://grafana.com/media/docs/loki/logo-grafana-loki.png" width="200">

### Architecture retenue

Cette solution repose sur trois composants complémentaires déployés de manière distribuée :

- **Loki** sera installé sur une **VM dédiée** (`monit-loki-ephecd-01`, VLAN 60 - 10.0.60.62) fonctionnant en conteneurs Docker. Loki constitue le moteur de stockage et d'indexation des logs, capable de gérer efficacement des volumes importants de données textuelles grâce à son indexation par labels.

- **Grafana** sera hébergé sur la même VM Loki, offrant une interface web intuitive pour la consultation, la recherche et la visualisation des logs. Grafana permettra de créer des dashboards personnalisés, d'effectuer des recherches avancées via le langage LogQL et de configurer des alertes basées sur des patterns spécifiques.

- **Promtail** sera déployé sous forme d'agent **sur chaque serveur et VM critique** de notre infrastructure (hyperviseurs Proxmox, contrôleurs de domaine, serveurs web, etc.). Promtail est responsable de la collecte en temps réel des fichiers de logs système (`/var/log/*.log`, `journald`, etc.), de leur étiquetage avec des métadonnées contextuelles (hostname, job, environnement) et de leur transmission vers Loki via le protocole HTTP natif (port 3100).

### Objectifs fonctionnels

Cette architecture nous permettra de :

- **Centraliser l'ensemble des logs** d'une façon unifiée, indépendamment de leur source d'origine.
- **Détecter rapidement les erreurs** et problèmes grâce à des requêtes LogQL ciblées.
- **Analyser les tendances** et corrélations entre événements sur différents systèmes.
- **Mettre en place des alertes proactives** sur des patterns critiques (ex: échecs d'authentification massifs, erreurs disque, etc.).
- **Préserver un historique** configurable (7 à 30 jours selon contraintes de stockage) pour les audits et analyses rétrospectives.

<img alt="loki" src="https://github.com/user-attachments/assets/f460d561-fe15-4be9-8b03-ccc36fc21849" />

### Avantages de cette solution

- **Faible empreinte** : Loki indexe uniquement les labels (clés/valeurs), pas le contenu des logs
- **Scalabilité horizontale** : facile d'ajouter des noeuds Loki ou Promtail
- **Écosystème Grafana** : intégration native avec Prometheus, Alertmanager et autres outils d'observabilité
- **Support multi-format** : JSON, Syslog, journald, fichiers texte standards
