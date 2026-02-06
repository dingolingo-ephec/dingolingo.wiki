## Architecture Logicielle : [Full-Stack Next.js & Prisma](https://www.prisma.io/)

Nous utilisons une stack moderne pour garantir performance et flexibilité.

* **Framework Web :** Next.js
* **ORM :** Prisma (avec Adapter PostgreSQL)
* **Base de Données :** PostgreSQL (Conteneurisé)
* **Style :** Tailwind CSS 4

<img src="https://uxwing.com/wp-content/themes/uxwing/download/brands-and-social-media/nextjs-icon.png" width="200">
<img src="https://d2eip9sf3oo6c2.cloudfront.net/tags/images/000/001/287/square_480/prismaHD.png" width="200">
<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/2/29/Postgresql_elephant.svg/960px-Postgresql_elephant.svg.png" width="200">
<img src="https://upload.wikimedia.org/wikipedia/commons/thumb/d/d5/Tailwind_CSS_Logo.svg/1280px-Tailwind_CSS_Logo.svg.png" width="200">

## 1. Infrastructure & Virtualisation

L'environnement est entièrement conteneurisé pour assurer la parité entre le développement et la production sur le serveur final.

<img src="https://upload.wikimedia.org/wikipedia/commons/1/1e/Docker_Logo.png" width="500">

1. **Conteneur Web (`nextjs_app`) :** Expose le service sur le port 3000, gère le rendu serveur (SSR) et les Server Actions.
2. **Conteneur DB (`postgres_db`) :** Base de données relationnelle persistante via un volume Docker.
3. **Gestion des Secrets :** Utilisation de fichiers `.env.local` exclus du tracking Git pour protéger les identifiants de la base de données et du LDAP.

## 2. Développement Backend & Base de Données

* **Modélisation (Schema Prisma) :** Mise en place d'une hiérarchie `Formation` > `Lesson` > `Exercise`.
* **Flexibilité :** Utilisation du type `JSONB` pour les options d'exercices, permettant de varier les types de questions (QCM, traduction, etc.).
* **Moteur de Quiz :** Développement du `QuizEngine`, un composant interactif avec barre de progression en temps réel et validation côté serveur.
* **Routage Dynamique :** Implémentation de routes `lessons/[id]` pour charger dynamiquement le contenu depuis PostgreSQL.

## 3. Sécurité & Authentification (LDAP)

L'accès à la plateforme est protégé et lié à l'infrastructure réseau de l'entreprise.

* **LDAP/AD :** Création d'un utilitaire de connexion pour lier les comptes utilisateurs au répertoire Active Directory.
* **Système de Mock :** Intégration d'un mode simulation permettant de tester le flux d'authentification sans serveur AD physique.
* **Audit :** Script `search_logs.sh` permettant de tracer les tentatives de connexion par IP et machine.

LDAP n'est malheureusement pas fonctionnel au moment de la remise du projet, cepandant le code est présent et prêt à être implémenté.

```
import ldap from 'ldapjs';

// Définir les rôles
const ROLES = {
  STUDENT: 1,
  ADMIN: 2,
};

export const verifyLDAPCredentials = (username: string, password: string): Promise<any> => {
  return new Promise((resolve, reject) => {
    // 1. Mode simulation pour avancer sans l'AD des collègues
    if (process.env.NEXT_PUBLIC_MOCK_AUTH === "true") {
      if (username === "admin" && password === "admin") {
        return resolve({ 
          displayName: "Admin de Test", 
          mail: "admin@entreprise.be",
          isAdmin: true  // Flag pour identifier l'admin
        });
      }
      // Utilisateur test normal
      if (password === "test") {
        return resolve({ 
          displayName: username, 
          mail: `${username}@entreprise.be`,
          isAdmin: false
        });
      }
      return reject(new Error("Identifiants de test incorrects"));
    }

    // 2. Connexion réelle à l'AD
    const client = ldap.createClient({ url: process.env.LDAP_URL! });
    const userDN = `cn=${username},${process.env.LDAP_BASE_DN}`;

    client.bind(userDN, password, (err) => {
      if (err) {
        client.unbind();
        return reject(err);
      }
      
      client.search(userDN, { scope: 'base' }, (err, res) => {
        if (err) {
          client.unbind();
          return reject(err);
        }

        res.on('searchEntry', (entry) => {
          // Correction du type : on utilise .pojo ou on cast en any pour le build
          resolve((entry as any).object || (entry as any).pojo);
        });
        
        res.on('error', (err) => reject(err));
        res.on('end', () => client.unbind());
      });
    });
  });
};

// Exporter les rôles pour les utiliser ailleurs
export { ROLES };
```

## 4. Architecture du projet : 

```
web_service/
├── .env.example          ← Template
├── .env.local            ← Secrets
├── .gitignore            ← Protège les secrets
├── docker-compose.yml    ← Production avec Traefik
├── docker-compose.dev.yml← Développement local
├── Dockerfile
├── package.json
├── prisma/
│   ├── schema.prisma
│   └── seed.ts
├── public/
│   └── logo.png
├── scripts/              ← Scripts bash utiles
├── src/
│   ├── app/
│   │   ├── api/          ← APIs protégées
│   │   ├── admin/        ← Protégé
│   │   ├── lessons/      ← Protégé
│   │   ├── login/        ← Public
│   │   └── ...
│   ├── components/
│   ├── lib/
│   │   ├── ldap.ts       ← Connexion AD
│   │   ├── prisma.ts
│   │   └── session.ts
│   └── middleware.ts     ← Security headers
└── README.md
```

Dernière mise à jour : Mercredi 04 Février 2026 par Nicolas HOEDENAEKEN.