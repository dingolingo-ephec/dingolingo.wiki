## **10h00 | Réunion de lancement : Organisation**

Définition de la structure de l'entreprise et répartition des responsabilités.

### Décisions

```
- Rédaction et validation de la Charte d'Équipe.
- Attribution des rôles de coordination et des pôles techniques (Sécurité, Administration, Web, Monitoring).
- Établissement des horaires de travail et des méthodes de communication.
```

## **14h30 | État des lieux technique et infrastructure**

Analyse de l'existant physique et débats sur l'architecture.

### Réalisations pratiques

```
- Accès internet opérationnel sur le routeur.
- Identification des deux serveurs physiques (Proxmox) : connectivité en cours de configuration.
```

### Conception

```
- Schémas logique et physique en phase de finalisation (WIP).
- Lancement de la réflexion sur le Web.
```

### Points de débat

Discussions sur le nombre de pare-feu (1 ou 2), le choix entre instances virtuelles ou physiques, et l'ajout éventuel de serveurs supplémentaires.

## **15h30 | Réunion de suivi avec M. Schalkwijk**

Revue des schémas d'infrastructure et conseils techniques.

```
- Modifications apportées suite au feedback :
- Intégration d'une interface de gestion dédiée.
- Abandon de la solution en cluster pour simplifier l'architecture.
- Mise en place d'une zone DMZ.
- Sécurisation du serveur Web : mise en œuvre d'une authentification via un contrôleur de domaine (DC) en mode "Read-Only".
- Arbitrage Firewall : Liberté totale accordée sur le choix entre virtuel ou physique.
```

Les schémas ont été mis à jour immédiatement durant la session pour refléter ces changements.

## **16h17 | Bilan de fin de journée**

### Avancement par pôle

```
- Administration Réseau : Communication établie entre les deux serveurs Proxmox. Déploiement d'OPNsense en cours.
- Web : Développement de l'interface Front-End quasiment achevé.
- Sécurité : Validation finale des schémas de sécurité.
- Documentation : Wiki structuré et mise à jour des rapports en cours.
```
### Avancement général
```
- Mise en place des bases organisationnelles du projet avec l’établissement de la charte et la planification initiale des tâches.
- Création de l’identité du groupe et des outils de travail : logo, nom du groupe, dépôt GitHub, adresse e-mail professionnelle et environnement OVH.
- Réservation du nom de domaine dingolingo.eu
- Début de la préparation du matériel physique et conception du schéma réseau, puis finalisation des schémas techniques.
- Installation de l’infrastructure de virtualisation : déploiement du routeur Internet, installation et configuration des deux serveurs Proxmox, mise en place du VLAN de management.
- Validation du schéma réseau lors de la réunion d’infrastructure.
- Vérification de la connectivité complète (communication entre les deux Proxmox, accès LAN et Internet).
- Début de l’installation des solutions firewall (pfSense) et création initiale des VLAN supplémentaires.
- Prototype du frontend applicatif.
- Structuration initiale du wiki et du dépôt GitHub du projet.
- Premières discussions inter-équipes concernant une éventuelle forêt Active Directory commune et la mise en place d’un tunnel VPN inter-sites.
```

```
- Objectifs prioritaires (Prochaines étapes) :
- Établissement de la Roadmap détaillée de la semaine.
- Développement du Back-End pour le portail Web.
- Configuration des flux et des règles de filtrage sur le Firewall.
- Mise en place d'un VLAN temporaire unique pour faciliter le travail collaboratif initial avant segmentation.
```

## **17h00 | Réunion inter-groupes (Collaboration avec le Groupe C)**

Alignement des infrastructures et définition des objectifs d'interconnexion avec la société **CrossTalk** (groupe C).

### Synthèse des échanges

```
- Présentation de l'avancement du Groupe D (basée sur la réunion de 16h).        
- Étude comparative avec les choix techniques du Groupe C :
    - Monitoring : Ils ont opté pour la suite LibreNMS couplée à un serveur Syslog.
    - Infrastructure : Leur schéma physique est validé, le schéma logique est en cours de finalisation.
    - Sécurité : Utilisation confirmée de la solution pfSense comme Firewall principal.
```

### Objectif commun déterminé

```
- Mise en place d'un tunnel VPN Site-to-Site pour permettre la communication sécurisée entre les deux infrastructures.
- Échéance fixée : Opérationnalité complète attendue pour le mercredi 04 février.
```

---

## Résuné de la journé en quelques photos

<table>
  <tr>
    <td><img src="https://github.com/dingolingo-ephec/dingolingo/blob/main/doc/photo1.jpg" width="400"></td>
    <td><img src="https://github.com/dingolingo-ephec/dingolingo/blob/main/doc/photo3.jpg" width="400"></td>
  </tr>
  <tr>
    <td><img src="https://github.com/dingolingo-ephec/dingolingo/blob/main/doc/photo4.jpg" width="400"></td>
    <td><img src="https://github.com/dingolingo-ephec/dingolingo/blob/main/doc/photo5.jpg" width="400"></td>
  </tr>
</table>

Dernière mise à jour : Lundi 03 Février 2026 par Nicolas HOEDENAEKEN.