# Fluxs : 

### 1. Interface : WAN

Action | Proto | Source | Destination | Port | Description
-- | -- | -- | -- | -- | --
Block | Any |RFC1918 | Any | Any | Any | AntiSpoofing(Bloquer les IP privées)
Pass | TCP | Any | HOST_RP | 443 | NAT vers HOST_RP (Reverse Proxy)
Pass | UDP | PfSense | NTP_Serv | 123 | Synchro Horloge Officielle
Block | Any | Any | Any | Any | Règle par défaut

### 2. Interfaces : IT (VLAN 10) & EMP (VLAN 20)

Action | Proto | Source | Destination | Port | Description
-- | -- | -- | -- | -- | --
Pass | TCP/UDP | NET_IT, NET_EMP | HOST_DC | Ports_AD | Authentification Active Directory (RWDC)
Pass | UDP | NET_IT, NET_EMP | PfSense | 123 | NTP (Heure)
Pass | TCP | NET_IT | HOST_LOKI | 443 | Envoi des logs vers Loki
Pass | TCP | NET_IT | HOST_ZABBIX | 443 | Monitoring Zabbix
Pass | Any | NET_EMP | ! RFC1918 | Any | Accès Internet (Tout sauf réseaux privés)
Pass | Any | NET_IT | NET_MGM, NET_ADMIN, NET_DMZ | Any | Accès de IT aux ressources sensibles
Block | Any | NET_IT,NET_EMP| Any | Any | Bloque l'accès par défaut

Pourquoi cette syntaxe ?

    Destination : Vous sélectionnez votre alias RFC1918 (qui contient 10.0.0.0/8, 192.168.0.0/16, 172.16.0.0/12).

    Invert Match (!): Vous cochez la case "Invert" (ou "Not") dans le champ destination.

    Logique : Le pare-feu comprend : "Si la destination n'est pas un de mes réseaux privés internes, alors c'est forcément Internet. J'autorise."

### 3. Interface : DMZ (VLAN 80)

Action | Proto | Source | Destination | Port | Description
-- | -- | -- | -- | -- | --
Pass | TCP | HOST_RP | HOST_WEB | 443 | Le Reverse Proxy parle au Web Serveur
Pass | TCP | HOST_WEB | HOST_DB | 3306/5432 | Le Web Server parle à la Base de Données*
Pass | TCP/UDP | HOST_WEB | HOST_RODC | Ports_AD | Le Web Server s'authentifie sur le RODC local
Pass | TCP | NET_DMZ | HOST_LOKI | 443 | Logs DMZ vers Loki
Pass | TCP | NET_DMZ | HOST_ZABBIX | 443 | Monitoring Zabbix
Block | Any | NET_DMZ| Any | Any | Bloque l'accès par défaut

### 4. Interface : MONIT (VLAN 60)

Action | Proto | Source | Destination | Port | Description
-- | -- | -- | -- | -- | --
Pass | TCP | HOST_ZABBIX | NET_MGM | 10050 | Zabbix poll vers tous les agents
Pass | UDP | HOST_ZABBIX | NET_MGM | 161 | SNMP vers infrastructure

### 5. Interface : AD (VLAN 70)

Action | Proto | Source | Destination | Port | Description
-- | -- | -- | -- | -- | --
Pass | TCP/UDP | HOST_DC | HOST_RODC | Ports_AD | Réplication AD vers le RODC (DMZ)
Pass | TCP | HOST_DC | HOST_LOKI | 3100 | Logs vers Loki
Pass | UDP | HOST_DC | PfSense | 123 | Récupération NTP

### 6. Interface : ADMIN (VLAN 100)

Action | Proto | Source | Destination | Port | Description
-- | -- | -- | -- | -- | --
Pass | TCP | HOST_JUMP | RFC1918 | 22, 3389 | Admin SSH/RDP vers toute l'infra
Pass | TCP | HOST_JUMP | HOST_ZABBIX | 80/443 | Accès interface Web Zabbix
Pass | TCP | HOST_JUMP | HOST_LOKI | 3000 | Accès interface Grafana (si sur ce serveur)
Pass | Any | NET_ADMIN | Any | Any | Accès complet Internet

# Règles : 

## Interface WAN : 

<img alt="rules1" src="https://github.com/user-attachments/assets/89355c42-39a5-4d27-9e2e-1d92cd42c5bd" />

## Interface LAN : 

<img alt="rules2" src="https://github.com/user-attachments/assets/22a886fe-3af8-4132-b140-f7bbb29ee53e" />

<img alt="rules3" src="https://github.com/user-attachments/assets/ae3a4460-d379-4cd1-b757-f398971af675" />

## Interface DMZ : 

<img alt="rules4" src="https://github.com/user-attachments/assets/84d06cc9-0fc6-437c-aad8-a08f9fb536cd" />

