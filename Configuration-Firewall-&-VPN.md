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

## FW1 (Haut)

### Interface WAN : 

<img alt="image" src="https://github.com/user-attachments/assets/4c0f0a71-0ed8-4480-89db-0dcadba83f6d" />


### Interface LAN : 

<img alt="image" src="https://github.com/user-attachments/assets/79827689-b272-4172-8559-840dde6b5900" />

<img alt="image" src="https://github.com/user-attachments/assets/336351dc-092c-4855-a402-66fba96169a4" />


### Interface DMZ : 

<img alt="image" src="https://github.com/user-attachments/assets/7a1950ab-85c5-462d-8ce7-f4cbb761ff2f" />

## FW2 (Bas)

### Interface WAN : 

<img alt="image" src="https://github.com/user-attachments/assets/55cc8cdf-6ccb-403b-a21d-c49fab9a4548" />

### Interface MGM : 

<img alt="image" src="https://github.com/user-attachments/assets/3373a3d3-3764-47c8-8c09-7e46823e875b" />

### Interface AD : 

<img alt="image" src="https://github.com/user-attachments/assets/a3f54cfe-7e03-4e3c-8fd5-9c15715501af" />

### Interface BACKUP : 

<img alt="image" src="https://github.com/user-attachments/assets/1636910e-1683-41a3-b29a-fa1ac672e575" />

### Interface MONIT : 

<img alt="image" src="https://github.com/user-attachments/assets/d3a39baa-28f2-45b4-b6bb-372719b4552d" />









