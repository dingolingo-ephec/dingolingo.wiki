## **09h00 | Réunion du matin: Organisation**

Mise au point de l'avancement du travail, établissement des objectifs journaliers et répartition des tâches.

### Objectifs journaliers : 

```
- Choix du logo
- Création des diagrammes de flux et de règles.
- Installation du firewall.
- Réflexion et création de l'active directory.
- Analyse technique pour l'installation du VPN.
- Création du backend.
```

**Questions** : 

```
- Quid des nouveaux schémas?
- Que mettre en place au niveau du backend?
```

## Etat de l'avancement avant la pause midi : 

Plusieurs étapes clés ont pu être complétée durant la matinée.

```
- connexion SSH sur le router.
- plan des flux et règles firewall bien avancé.
- installation de Proxmox complétée.
- création de containers Docker.
- installation de PFSense.
```

### Problèmes rencontrés : 

```
- problème avec le nom de domaine (non validé par OVH)
- pas de connexion internet sur la LAN
- pas de connexion internet sur le router (réglé rapidement)
```

## Team building - Pizza party

Ce mardi, afin de consolider les relations et l'entente au sein de l'équipe, nous avons décidé d'organiser un déjeuner commun et avons dégusté un repas convivial.\
Voir photos ci-dessous


## **16h30 | Réunion du soir: Résumé de la journée**

Cette réunion avait pour but d'établir un état de l'avancement du projet et de définir les futurs objectifs.

### Objectifs accomplis

```
- Installation et configuration initiale de pfSense, avec accès SSH au routeur opérationnel.
- Correction du schéma réseau suite aux retours pédagogiques.
- Confirmation du nom de domaine du projet.
- Création d'une DB fonctionnelle.
- Développement du backend et mise en place du service LDAP, en attente de l’intégration complète avec l’Active Directory et l’infrastructure applicative.
- Creation de l'Active Directory
- Installation d'un système de monitoring (Zabbix), fonctionnel.
- Rédaction et début d’implémentation des premières règles de firewall.
- Installation VPN(OpenVPN), actuellement non fonctionnel en attente de la configuration complète de l’interface WAN et de l’installation des paquets nécessaires.
- Configuration initiale du switch L3
- Fonctionnement provisoire de l’infrastructure sur le VLAN 1 en attendant la segmentation complète.
- Création de multiples VMs
```

### Collaboration (groupe C)

Les deux groupes sont très similaires au niveau de l'avancement. Cependant, la ou notre groupe (groupe D) a du retard par rapport au groupe C (VPN, config physique, backend), nous sommes par contre plus avancé au niveau de l'Active Directory, de la création des VMs et des hyperviseurs ainsi qu'au niveau du monitoring.
Nous collaborons afin de pallier à nos retards respectifs et l'objectif d'installer un VPN joignant les deux sites (IPsec) pour mercredi après-midi est toujours de mise. 

---

## Résuné de la journé en quelques photos

<table>
  <tr>
    <td><img src="https://github.com/dingolingo-ephec/dingolingo/blob/main/doc/photo2.jpg" width="400"></td>
    <td><img src="https://github.com/dingolingo-ephec/dingolingo/blob/main/doc/photo6.jpg" width="400"></td>
  </tr>
  <tr>
    <td><img src="https://github.com/dingolingo-ephec/dingolingo/blob/main/doc/photo7.jpg" width="400"></td>
    <td><img src="https://github.com/dingolingo-ephec/dingolingo/blob/main/doc/photo8.jpg" width="400"></td>
  </tr>
</table>


Dernière mise à jour : Lundi 04 Février 2026 par Nicolas HOEDENAEKEN.