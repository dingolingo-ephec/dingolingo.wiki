# Topologie et plan d'adressage : 

## Topologie logique : 

<img width="1011" height="911" alt="dingolingo_schema-logique" src="https://github.com/user-attachments/assets/b6096c63-0243-4bd8-ac41-ed7cc1423d2b" />

### VLAN et plans d’adressage

#### Tableau des VLAN

| VLAN | Nom / Usage        | Réseau         | Passerelle prévue |
|------|--------------------|----------------|-------------------|
| WAN  | Lien Internet      | 193.190.65.80/28 | 193.190.65.81 (gateway opérateur) |
| FW   | Transit FW–L3      | 192.168.0.0/30 | 192.168.0.1 ou .2 (routeur/pfSense) |
| LAN  | Transit L3–FW      | 192.168.2.0/30 | 192.168.2.1 ou .2 (L3/pfSense) |
| ADMIN 100 | Réseau admin / Jump | 10.0.100.0/24 | 10.0.100.254 |
| MGM 90   | Management      | 10.0.90.0/24   | 10.0.90.254 |
| DMZ 80   | DMZ Web / Proxy | 10.0.80.0/24   | 10.0.80.254 |
| AD 70    | Active Directory | 10.0.70.0/24  | 10.0.70.254 |
| MONIT 60 | Monitoring      | 10.0.60.0/24   | 10.0.60.254 |
| EMP 20   | Clients employés | 10.0.20.0/24  | 10.0.20.254 |
| IT 10    | Postes IT       | 10.0.10.0/24   | 10.0.10.254 |
#
### Adresses statiques 

| Réseau / VLAN   | Adresse IP       | Équipement / Rôle               |
|-----------------|------------------|---------------------------------|
| WAN             | 193.190.65.81    | Passerelle Internet opérateur   |
| WAN             | 193.190.65.86    | Routeur r-ephecd-01             |
| FW (192.168.0.0/30)  | 192.168.0.1      | r-ephecd-01 (côté FW)           |
| FW (192.168.0.0/30)  | 192.168.0.2      | vfw-pfsense-ephecd-01           |
| LAN (192.168.2.0/30) | 192.168.2.1      | swl3-ephecd-01 (SVI transit)    |
| LAN (192.168.2.0/30) | 192.168.2.2      | vfw-pfsense-ephecd-02           |
| MGM 90          | 10.0.90.254      | swl3-ephecd-01 (gateway VLAN 90) |
| MGM 90          | 10.0.90.231      | swl2-ephecd-01                  |
| MGM 90          | 10.0.90.232      | swl2-ephecd-02                  |
| MGM 90          | 10.0.90.233      | swl2-ephecd-03                  |
| ADMIN 100       | 10.0.100.254     | swl3-ephecd-01 (gateway VLAN 100) |
| ADMIN 100       | 10.0.100.11      | jump-ephecd-01                  |
| DMZ 80          | 10.0.80.254      | swl3-ephecd-01 (gateway VLAN 80) |
| DMZ 80          | 10.0.80.81       | rp-traefic-ephecd-01            |
| DM


## Topologie physique : 

<img width="1421" height="1021" alt="dingolingo_schema-physique" src="https://github.com/user-attachments/assets/28454242-449b-46e7-be77-86be2376a842" />
