# Reverse proxy - Traefik 

<img width="191" height="264" alt="image" src="https://github.com/user-attachments/assets/57c7db9d-fa71-4cd8-8c18-da4849a4fbcf" />

## 1. Objectif du reverse proxy

Traefik est utilisé comme **reverse proxy HTTPS** en frontal de notre application de formation en ligne.  
Il assure :  
- la terminaison TLS (certificats Let’s Encrypt) ;  
- la redirection HTTP → HTTPS ;  
- le routage vers le container Next.js ;  
- l’injection d’en‑têtes de sécurité supplémentaires ;  
- la préparation au scaling horizontal (plusieurs instances d’app).

***

## 2. Architecture globale

Schéma logique :

- Internet  
  → Firewall (pfSense / autre)  
  → **Traefik** (ports 80/443 exposés)  
  → réseau Docker `web`  
  → **container `app` Next.js** (port interne 3000)  
  → réseau Docker `internal`  
  → **PostgreSQL** (non exposé à Internet).

Deux réseaux Docker sont déclarés :  

```yaml
networks:
  web:
    external: false
  internal:
    external: false
```  

- `web` : communication Traefik ↔ app.  
- `internal` : communication app ↔ base de données, isolée du reste. 

Traefik n’a accès qu’au réseau `web`. La base PostgreSQL n’est joignable que depuis le container application. 

***

## 3. Configuration de Traefik (docker‑compose)

### 3.1 Service `traefik`

Extrait de `docker-compose.yml` :

```yaml
services:
  traefik:
    image: traefik:v3.0
    container_name: traefik
    env_file:
      - .env.local
    command:
      - "--api.dashboard=true"
      - "--api.insecure=false"
      - "--providers.docker=true"
      - "--providers.docker.exposedbydefault=false"
      - "--entrypoints.web.address=:80"
      - "--entrypoints.websecure.address=:443"
      - "--entrypoints.web.http.redirections.entryPoint.to=websecure"
      - "--entrypoints.web.http.redirections.entryPoint.scheme=https"
      - "--certificatesresolvers.letsencrypt.acme.tlschallenge=true"
      - "--certificatesresolvers.letsencrypt.acme.email=${ACME_EMAIL:-admin@example.com}"
      - "--certificatesresolvers.letsencrypt.acme.storage=/letsencrypt/acme.json"
      - "--log.level=INFO"
      - "--accesslog=true"
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock:ro
      - letsencrypt_data:/letsencrypt
    networks:
      - web
      - internal
    labels:
      - "traefik.enable=false"
    restart: unless-stopped
```  


Points importants :

- **Providers Docker**  
  `--providers.docker=true` et `exposedbydefault=false` obligent à activer explicitement Traefik sur chaque service via des labels.

- **Entrypoints**  
  - `web` sur port 80 (HTTP)  
  - `websecure` sur port 443 (HTTPS) 

- **Redirection HTTP → HTTPS**  
  L’entrypoint `web` redirige automatiquement vers `websecure`, ce qui force l’utilisation du HTTPS.

- **Let’s Encrypt**  
  - `tlschallenge=true` : mode de challenge TLS.  
  - `email` : contact ACME.  
  - `storage=/letsencrypt/acme.json` : stockage des certificats persistants dans un volume.  
  Les certificats sont renouvelés automatiquement par Traefik. 

- **Logs**  
  `--accesslog=true` et `--log.level=INFO` activent les logs d’accès et les logs système Traefik (utile pour le troubleshooting et l’audit). 

- **Sécurité du dashboard**  
  - Dashboard activé (`api.dashboard=true`) mais non exposé (`api.insecure=false`).  
  - De plus, un label `traefik.enable=false` désactive l’exposition via labels sur ce service, ce qui évite que le dashboard soit accessible publiquement par erreur. 

***

## 4. Intégration de l’application Next.js

### 4.1 Service `app`

Extrait de `docker-compose.yml` :

```yaml
  app:
    build: .
    container_name: nextjs_app
    env_file:
      - .env.local
    environment:
      - NODE_ENV=production
    depends_on:
      - db
    networks:
      - web
      - internal
    labels:
      - "traefik.enable=true"
      - "traefik.http.routers.dingolingo.rule=Host(`${DOMAIN:-localhost}`)"
      - "traefik.http.routers.dingolingo.entrypoints=websecure"
      - "traefik.http.routers.dingolingo.tls.certresolver=letsencrypt"
      - "traefik.http.services.dingolingo.loadbalancer.server.port=3000"
      - "traefik.http.routers.dingolingo.middlewares=security-headers"
      - "traefik.http.middlewares.security-headers.headers.frameDeny=true"
      - "traefik.http.middlewares.security-headers.headers.contentTypeNosniff=true"
      - "traefik.http.middlewares.security-headers.headers.browserXssFilter=true"
      - "traefik.http.middlewares.security-headers.headers.stsSeconds=31536000"
      - "traefik.http.middlewares.security-headers.headers.stsIncludeSubdomains=true"
    restart: unless-stopped
```  


### 4.2 Routage HTTP

- **Activation Traefik** :  
  `traefik.enable=true` indique que ce service doit être pris en compte par le provider Docker. 

- **Router `dingolingo`** :  
  - `rule=Host(\`${DOMAIN:-localhost}\`)` : Traefik dirige les requêtes dont le Host est le domaine configuré (par ex. `dingolingo.eu`) vers ce router.  
  - `entrypoints=websecure` : le router n’écoute que sur 443 (HTTPS).  
  - `tls.certresolver=letsencrypt` : utilise le resolver ACME défini dans le service Traefik pour obtenir un certificat TLS. 
- **Service backend** :  
  `loadbalancer.server.port=3000` signifie que Traefik doit router vers le port 3000 du container `app`, qui est le port exposé par Next.js. 

### 4.3 Middlewares de sécurité

Le router applique le middleware `security-headers` :  

```yaml
- "traefik.http.routers.dingolingo.middlewares=security-headers"
- "traefik.http.middlewares.security-headers.headers.frameDeny=true"
- "traefik.http.middlewares.security-headers.headers.contentTypeNosniff=true"
- "traefik.http.middlewares.security-headers.headers.browserXssFilter=true"
- "traefik.http.middlewares.security-headers.headers.stsSeconds=31536000"
- "traefik.http.middlewares.security-headers.headers.stsIncludeSubdomains=true"
```  


Ces directives ajoutent automatiquement aux réponses HTTP :  
- `X-Frame-Options: DENY`  
- `X-Content-Type-Options: nosniff`  
- `X-XSS-Protection: 1; mode=block` (via `browserXssFilter`)  
- `Strict-Transport-Security: max-age=31536000; includeSubDomains`  

Ces en‑têtes complètent les headers de sécurité mis en place dans le middleware Next.js (CSP, Permissions-Policy, etc.). 

***

## 5. Gestion des certificats TLS (Let’s Encrypt)

### 5.1 Flux de création

1. Au démarrage, Traefik lit la configuration ACME (`certificatesresolvers.letsencrypt.*`). 
2. Lors de la première requête HTTPS sur le domaine configuré (`DOMAIN`), Traefik déclenche un challenge TLS pour Let’s Encrypt. 
3. Une fois le certificat validé, il est stocké dans `/letsencrypt/acme.json`, monté dans le volume `letsencrypt_data`. 
4. Les renouvellements sont gérés automatiquement avant expiration.

### 5.2 Aspects pratiques

- L’adresse mail de contact ACME peut être configurée via `ACME_EMAIL` dans `.env.local`. 
- En cas de tests intensifs, on peut passer temporairement sur le serveur de staging Let’s Encrypt (directive commentée dans la config). 

***

## 6. Séparation des environnements

### 6.1 Production

- Utilisation de `docker-compose.yml` avec Traefik, app en `NODE_ENV=production` et PostgreSQL sans port exposé. 
- Les seules ouvertures depuis Internet sont les ports 80 et 443 du container Traefik, mappés sur l’hôte. 
- Sécurité renforcée par les middlewares d’en-têtes, la redirection HTTPS, et la non‑exposition directe du port 3000. 

### 6.2 Développement local

En développement, un fichier `docker-compose.dev.yml` est utilisé :  

```yaml
services:
  app:
    build: .
    ports:
      - "3000:3000"
    env_file:
      - .env.local
    environment:
      - NODE_ENV=development
    depends_on:
      - db
  db:
    image: postgres:15-alpine
    ports:
      - "5432:5432"
```  


- Ici, Traefik n’est pas utilisé : l’app est accessible directement sur `localhost:3000`. 
- La configuration Traefik est donc réservée au **déploiement de production**. 
***

## 7. Résumé des bénéfices

En résumé, notre reverse proxy Traefik apporte :

- **Sécurité**  
  - HTTPS obligatoire (redirection + HSTS)  
  - En‑têtes de sécurité côté proxy  
  - Non‑exposition des services internes (DB, port app direct).

- **Simplicité de déploiement**  
  - Configuration déclarative via labels Docker  
  - Certificats Let’s Encrypt automatiques (pas de gestion manuelle).

- **Évolutivité**  
  - Possibilité d’ajouter plusieurs containers `app` et de laisser Traefik faire le load balancing  
  - Ajout futur d’autres services web (par exemple : interface d’admin infra) via de nouveaux routers/labels.

