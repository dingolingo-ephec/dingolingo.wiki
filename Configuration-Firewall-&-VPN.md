### 1. Interface : WAN


Action | Proto | Source | Destination | Port | Description
-- | -- | -- | -- | -- | --
Pass | TCP | Any | WAN_VIP | 80, 443 | NAT vers HOST_RP (Reverse Proxy)
Block | Any | Any | Any | Any | Règle par défaut

### 2. Interfaces : IT (VLAN 10) & EMP (VLAN 20)

Action | Proto | Source | Destination | Port | Description
-- | -- | -- | -- | -- | --
Pass | TCP/UDP | NET_IT, NET_EMP | HOST_DC | Ports_AD | Authentification Active Directory (RWDC)
Pass | UDP | NET_IT, NET_EMP | HOST_DC | 123 | NTP (Heure)
Pass | TCP | NET_IT, NET_EMP | HOST_LOKI | 3100 | Envoi des logs vers Loki
Block | Any | NET_IT, NET_EMP | RFC1918 | Any | ISOLATION : Bloque accès MGM, ADMIN, DMZ, etc.
Pass | Any | NET_IT, NET_EMP | Any | Any | Accès Internet

### 3. Interface : DMZ (VLAN 80)

Action | Proto | Source | Destination | Port | Description
-- | -- | -- | -- | -- | --
Pass | TCP | HOST_RP | HOST_WEB | 80 | Le Reverse Proxy parle au Web Serveur
Pass | TCP | HOST_WEB | HOST_DB | 3306/5432 | Le Web Server parle à la Base de Données*
Pass | TCP/UDP | HOST_RODC | HOST_DC | Ports_AD | Le RODC parle aux DC principaux (Auth Forwarding)
Pass | TCP/UDP | HOST_WEB | HOST_RODC | Ports_AD | Le Web Server s'authentifie sur le RODC local
Pass | TCP | NET_DMZ | HOST_LOKI | 3100 | Logs DMZ vers Loki
Block | Any | NET_DMZ | RFC1918 | Any | ISOLATION STRICTE
Pass | TCP | NET_DMZ | Any | 80, 443 | Mises à jour Système (Internet)

### 4. Interface : MONIT (VLAN 60)

Action | Proto | Source | Destination | Port | Description
-- | -- | -- | -- | -- | --
Pass | TCP | HOST_ZABBIX | RFC1918 | 10050 | Zabbix poll vers tous les agents
Pass | UDP | HOST_ZABBIX | RFC1918 | 161 | SNMP vers infrastructure
Pass | TCP | HOST_ZABBIX | Any | 25/587 | Envoi d'alertes mail

### 5. Interface : AD (VLAN 70)

Action | Proto | Source | Destination | Port | Description
-- | -- | -- | -- | -- | --
Pass | TCP/UDP | HOST_DC | HOST_RODC | Ports_AD | Réplication AD vers le RODC (DMZ)
Pass | TCP | HOST_DC | HOST_LOKI | 3100 | Logs vers Loki
Pass | TCP/UDP | HOST_DC | Any | 53, 123 | DNS Forwarders et NTP vers Internet
Block | Any | NET_AD | RFC1918 | Any | Isolation

### 6. Interface : ADMIN (VLAN 100)

Action | Proto | Source | Destination | Port | Description
-- | -- | -- | -- | -- | --
Pass | TCP | HOST_JUMP | RFC1918 | 22, 3389 | Admin SSH/RDP vers toute l'infra
Pass | TCP | HOST_JUMP | HOST_ZABBIX | 80/443 | Accès interface Web Zabbix
Pass | TCP | HOST_JUMP | HOST_LOKI | 3000 | Accès interface Grafana (si sur ce serveur)
Pass | Any | NET_ADMIN | Any | Any | Accès complet Internet

