# Sécurité

Cette page décrit l'ensemble des mesures de sécurité mises en place sur les appareils du réseau.

## Sécurisation des Commutateurs (Switching)

La sécurité de la couche 2 (Liaison de données) est critique pour empêcher les attaques locales telles que le *Man-in-the-Middle*, le *Flooding* ou l'usurpation d'identité. Voici les mesures concrètes appliquées sur nos commutateurs Cisco.

### Durcissement global et administratif

Afin d'éviter la lecture des mots de passe en clair dans les fichiers de configuration (par exemple via un `show run`), nous chiffrons tous les mots de passe système. De plus, nous limitons la découverte du réseau par des tiers en désactivant CDP sur les ports utilisateurs.

* **Service Password Encryption** : Chiffre les mots de passe (type 7).
* **CDP (Cisco Discovery Protocol)** : Désactivé sur les ports d'accès pour ne pas divulguer d'informations sensibles (modèle, IP, version OS) aux utilisateurs finaux.

```bash
# Configuration de base
(config)# service password-encryption

! Désactivation de CDP sur les ports utilisateurs
(config)# interface range FastEthernet0/2-24
(config-if)# no cdp enable
(config-if)# exit

! Maintien de CDP uniquement sur les liens entre équipements (Uplink)
(config)# interface FastEthernet0/1
(config-if)# cdp enable

```

### Protection contre les attaques DHCP (DHCP Snooping)

Le **DHCP Snooping** permet de lutter contre le *DHCP Flooding* (épuisement du pool d'adresses) et l'installation de serveurs DHCP pirates (*Rogue DHCP*).

* Le switch surveille les échanges DHCP.
* Seul le port **Uplink** (vers le routeur/serveur légitime) est "Trust" (de confiance). Les ports utilisateurs sont "Untrust" et ne peuvent pas envoyer d'offres DHCP (DHCPOFFER).
* La commande `no ip dhcp snooping information option` est ajoutée pour éviter les erreurs de rejet de paquets (Option 82) lors du relais vers le serveur.

```bash
# Mise en place du DHCP Snooping
! Activation globale
(config)# ip dhcp snooping
(config)# ip dhcp snooping vlan 10,90
(config)# no ip dhcp snooping information option

! Configuration du port de confiance (Vers Routeur/Serveur)
(config)# interface FastEthernet0/1
(config-if)# ip dhcp snooping trust

```

### Protection contre l'ARP Poisoning (DAI)

L'**ARP Spoofing** (ou Cache Poisoning) permet à un attaquant de s'interposer dans les communications. Nous utilisons **Dynamic ARP Inspection (DAI)**.

* Le switch vérifie la conformité des paquets ARP par rapport à la base de données créée par le DHCP Snooping (liaison IP  MAC).
* Les paquets ARP invalides sont rejetés.
* Un *rate-limit* est appliqué pour empêcher le *ARP Flooding* qui pourrait surcharger le CPU du switch.

```bash
# Configuration de Dynamic ARP Inspection
! Activation par VLAN
(config)# ip arp inspection vlan 10

! Le port Uplink ne doit pas être filtré
(config)# interface FastEthernet0/1
(config-if)# ip arp inspection trust

! Protection contre le flood ARP sur les ports utilisateurs
(config)# interface range FastEthernet0/2-24
(config-if)# ip arp inspection limit rate 15

```

### Protection de l'architecture VLAN (DTP & Hopping)

Pour empêcher le *VLAN Hopping* (saut de VLAN) où un attaquant force la négociation d'un lien Trunk pour accéder à des réseaux restreints :

* Les ports utilisateurs sont forcés en mode **Access**.
* Le protocole DTP (*Dynamic Trunking Protocol*) est désactivé via `switchport nonegotiate`.

```bash
# Désactivation de la négociation DTP
! Configuration de l'Uplink (Trunk statique sans négo)
(config)# interface FastEthernet0/1
(config-if)# description Uplink_Trunk
(config-if)# switchport mode trunk
(config-if)# switchport nonegotiate

! Verrouillage des ports utilisateurs
(config)# interface range FastEthernet0/2-24
(config-if)# switchport mode access
(config-if)# switchport nonegotiate

```

### Protection STP et Port Security

Enfin, nous sécurisons la topologie réseau et l'accès physique.

1. **STP Security :**
* **BPDU Guard :** Si un utilisateur branche un switch non autorisé, le port se coupe immédiatement pour éviter les boucles.
* **Root Guard :** Empêche un équipement tiers de devenir le pont racine (*Root Bridge*) et de détourner le trafic.


2. **Port Security :** Limite le nombre d'adresses MAC sur un port pour empêcher le *MAC Flooding* (saturation de la table CAM).

```bash
# STP et Port Security
! Sécurisation Spanning-Tree
(config)# spanning-tree bpduguard enable
(config)# spanning-tree guard root

! Activation de la sécurité de port (Par défaut : Max 1 MAC)
(config)# interface range FastEthernet0/2-10
(config-if)# switchport port-security

```

### Durcissement des équipements (Device Hardening)

*[Description des mesures prises pour sécuriser l'accès aux routeurs et switchs]*

* **Accès distant :** Configuration de SSHv2 uniquement (Telnet désactivé).
* **Authentification :** Mots de passe chiffrés (service password-encryption) et utilisateurs locaux sécurisés.
* **Bannières :** Mise en place de bannières d'avertissement (MOTD).

### Sécurité de Niveau 2 (Switching)

*[Description des protections contre les attaques locales]*

* **Port Security :** Limitation du nombre d'adresses MAC par port.
* **DHCP Snooping :** Protection contre les serveurs DHCP non autorisés.
* **Dynamic ARP Inspection (DAI) :** Protection contre l'ARP Spoofing.
* *[À compléter]*