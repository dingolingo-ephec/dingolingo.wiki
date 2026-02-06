## **09h00 | Réunion du matin: Organisation**

Mise au point de l'avancement du travail, établissement des objectifs journaliers et répartition des tâches.

### Objectifs journaliers : 

```
- Configurer le deuxième firewall
- Configurer l'Active Directory
- Configurer les sécurités
- Configurer les systèmes de monitoring
- Checking des connectivité
```


### Problèmes rencontrés : 

```
- Pas de connexion avec les agents Zabbix
- Pas de connexion internet sur l'AD
- VPN intersites non fonctionnel
- VPN client-side non fonctionnel
- FW2 non connecté
- Le système d’authentification web reste non fonctionnel, en attente du rétablissement de la connectivité Internet de l’Active Directory.
```

## **16h30 | Réunion du soir: Résumé de la journée**

Cette réunion avait pour but d'établir un état de l'avancement du projet et de définir les futurs objectifs.

### Objectifs accomplis

```
- Finalisation de la configuration de l’interface WAN ainsi que des règles du second firewall (FW2).
- FW1 fonctionnel
- Sécurisation du switch Layer 2 et renforcement de la configuration de sécurité du switch Layer 3.
- Déploiement et configuration du deuxième pfSense, avec mise en place des interfaces réseau associées.
- Site déployé
- Réalisation de plusieurs opérations de troubleshooting général sur l’infrastructure.
- Déploiement de l’Active Directory, actuellement fonctionnel mais sans accès Internet, ce qui bloque certaines intégrations applicatives.
- Monitoring installé (Zabbix, Loki, Backup)
- Mise en place d’un backup journalier de la base de données, stocké au niveau du datacenter.
- Sécurité switch L2
- Sécurité switch L3
- Organisation interne de l’équipe et lancement de la préparation du support de présentation (PowerPoint) du projet.
```

### Collaboration (groupe C)

Tentative de tunnel VPN intersites, malheureusement cela n'a pas abouti pour cause non connues. 

---

## Résuné de la journé en quelques photos

<table>
  <tr>
    <td><img src="https://github.com/dingolingo-ephec/dingolingo/blob/main/doc/photo13.jpg" width="400"></td>
    <td><img src="https://github.com/dingolingo-ephec/dingolingo/blob/main/doc/photo14.jpg" width="400"></td>
  </tr>
  <tr>
    <td><img src="https://wsrv.nl/?url=raw.githubusercontent.com/dingolingo-ephec/dingolingo/main/doc/photo15.png&rot=90&w=600"</td>
    <td><img src="https://github.com/dingolingo-ephec/dingolingo/blob/main/doc/photo16.jpg" width="600"></td>
  </tr>
</table>