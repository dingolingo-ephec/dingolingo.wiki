```
┌─────────────────────────────────────────────────────────┐
│  EN PRODUCTION (NEXT_PUBLIC_MOCK_AUTH="false")          │
├─────────────────────────────────────────────────────────┤
│                                                         │
│   Utilisateur tape : jean.dupont / MonVraiMotDePasse    │
│         │                                               │
│         ▼                                               │
│   Le code (ldap.ts) contacte le VRAI serveur AD :       │
│                                                         │
│   ┌─────────────────────────────────────┐               │
│   │  SERVEUR ACTIVE DIRECTORY           │               │
│   │  (géré par ton équipe AD)           │               │
│   │  IP: 192.168.x.x:389                │               │
│   │                                     │               │
│   │  Utilisateurs:                      │               │
│   │  - jean.dupont (IT)                 │               │
│   │  - marie.martin (Direction)         │               │
│   │  - admin (Admin)                    │               │
│   │  - ...                              │               │
│   └─────────────────────────────────────┘               │
│         │                                               │
│         ▼                                               │
│   AD vérifie : "jean.dupont existe ? Mdp correct ?"     │
│         │                                               │
│         ▼                                               │
│   SI OUI → Connexion autorisée                          │
│   SI NON → Erreur "Identifiants incorrects"             │
│                                                         │
└─────────────────────────────────────────────────────────┘
```