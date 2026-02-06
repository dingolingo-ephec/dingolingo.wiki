## **09h00 | Réunion du matin: Organisation**

Mise au point de l'avancement du travail, établissement des objectifs journaliers et répartition des tâches.

### Objectifs journaliers : 

```
- égaliser la RAM des serveurs.
- connexions L3.
- création des différents VLANs.
- création des interfaces de MGM.
- fusionner le côté auth/ldap et la partie DB et connecter le tout a l'Active Directory
- effectuer le frontend
- sécurités sur les appareils (arp spoofing,...)
- VPN inter-groupe avec le groupe C
```

**Questions** : 

```
- Quid du VPN inter-groupe
```


### Problèmes rencontrés : 

```
- Pas de connexion internet depuis le L3
- Pas de connexion internet depuis le firewall
```

## **16h00 | Réunion du soir: Résumé de la journée**

Cette réunion avait pour but d'établir un état de l'avancement du projet et de définir les futurs objectifs.

### Objectifs accomplis

```
- Connection du switch L3 à internet
- Création et configuration opérationnelle des VLAN ainsi que des interfaces de management.
- Configuration des routes internes sur pfSense pour permettre la communication entre les environnements Proxmox.
- Finalisation des règles du premier firewall (FW1) et validation des connexions administration → infrastructure.
- Avancer dans le frontend
- Fusion de l'Authentification/LDAP à la DB
- Création de routes PFSense pour le Vlan 90 (correction du problème de connexion internet)
```

### Prochains objectifs : 

```
- Configurer le second firewall
- Installer et configurer les systèmes de monitoring
- Configurer l'Active Directory
- Installer les sécurités sur les différents appareils
- Procéder à une vérification complète et minutieuse de l'ensemble du réseau
- Terminer et déployer le site web 
```

### Collaboration (groupe C)

```
Après discussion avec le second groupe, nous nous sommes rendu compte que plusieurs facteurs retarderaient fortement, 
si ce n'est empêcheraient complètement l'installation du tunnel VPN.

* Du coté du groupe C, un retard considérable et de nombreux problèmes techniques liés à une erreur d'adressage.
* Du coté du groupe D, une difficulté jugée trop importante que pour se permettre d'assigner un ou plusieurs membres sur l'installation du VPN.
```

---

## Résuné de la journé en quelques photos

<table>
  <tr>
    <td><img src="https://github.com/dingolingo-ephec/dingolingo/blob/main/doc/photo9.jpg" width="400"></td>
    <td><img src="https://github.com/dingolingo-ephec/dingolingo/blob/main/doc/photo10.jpg" width="400"></td>
  </tr>
  <tr>
    <td><img src="https://github.com/dingolingo-ephec/dingolingo/blob/main/doc/photo11.jpg" width="400"></td>
    <td><img src="https://github.com/dingolingo-ephec/dingolingo/blob/main/doc/photo12.jpg" width="400"></td>
  </tr>
</table>


