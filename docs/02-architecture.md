# Architecture du système

Vue d'ensemble de l'architecture technique d'ARKIVE.

## Vue d'ensemble

ARKIVE est une application mobile avec un backend API REST. L'architecture suit le pattern client-serveur classique avec traitement asynchrone des documents.

```
┌─────────────┐         HTTP/REST         ┌─────────────┐
│   Mobile    │ ◄────────────────────────► │   Backend   │
│  (React     │                             │  (Express   │
│   Native)   │                             │   + TS)     │
└─────────────┘                             └─────────────┘
                                                    │
                                                    ▼
                                          ┌─────────────────┐
                                          │   PostgreSQL    │
                                          │   + Prisma      │
                                          └─────────────────┘
                                                    │
                                                    ▼
                                          ┌─────────────────┐
                                          │     Redis       │
                                          │   + BullMQ      │
                                          └─────────────────┘
                                                    │
                    ┌──────────────────────────────┼──────────────────────────────┐
                    ▼                              ▼                              ▼
          ┌──────────────┐              ┌──────────────┐              ┌──────────────┐
          │   Google     │              │    OpenAI    │              │  Scaleway    │
          │   Vision     │              │   GPT-4o     │              │   Object     │
          │     API      │              │    Mini     │              │   Storage    │
          └──────────────┘              └──────────────┘              └──────────────┘
```

## Stack technique

### Backend

- **Runtime** : Node.js 20+
- **Framework** : Express.js 4.19
- **Langage** : TypeScript 5.6
- **ORM** : Prisma 5.21
- **Base de données** : PostgreSQL 16
- **Cache/Queue** : Redis 7 + BullMQ 5.64
- **Validation** : Zod 3.23

### Frontend

- **Framework** : React Native 0.81.5
- **Plateforme** : Expo SDK 54
- **Navigation** : React Navigation 7
- **Langage** : TypeScript 5.9
- **HTTP Client** : Axios 1.13

### Services externes

- **OCR** : Google Cloud Vision API
- **Classification IA** : OpenAI GPT-4o Mini
- **Stockage** : Scaleway Object Storage (S3-compatible)

## Flux de données

### Upload et traitement d'un document

```
1. User scanne document
   ↓
2. Mobile → POST /documents/upload
   ↓
3. Backend sauvegarde fichier temporaire
   ↓
4. Backend crée Document (status: DRAFT)
   ↓
5. Backend ajoute job à queue BullMQ
   ↓
6. Backend répond immédiatement (200 OK)
   ↓
7. Worker BullMQ traite le job :
   ├─→ OCR (Google Vision)
   ├─→ Classification (OpenAI)
   ├─→ Upload Scaleway
   └─→ Update BDD (status: READY)
   ↓
8. Mobile refresh → Document apparaît avec status READY
```

### Récupération d'un document

```
1. Mobile → GET /documents/:id
   ↓
2. Backend récupère document depuis PostgreSQL
   ↓
3. Backend génère signed URL Scaleway (expiration 1h)
   ↓
4. Backend retourne document + signed URL
   ↓
5. Mobile affiche document avec image
```

## Architecture backend

### Structure des dossiers

```
arkive-backend/
├── src/
│   ├── config/          # Configuration (database, env)
│   ├── middleware/      # Middleware Express (auth, upload)
│   ├── routes/          # Routes API
│   ├── services/        # Services métier
│   └── index.ts         # Point d'entrée
├── prisma/
│   ├── schema.prisma    # Schéma BDD
│   └── migrations/      # Migrations
└── docs/                # Documentation
```

### Services

- **OCR Service** : Extraction texte depuis images
- **Classification Service** : Classification IA des documents
- **Storage Service** : Upload/Delete fichiers Scaleway
- **Signed URL Service** : Génération URLs temporaires
- **Queue Service** : Traitement asynchrone BullMQ

### Routes API

- `/auth/*` : Authentification
- `/documents/*` : Gestion documents
- `/categories/*` : Catégories
- `/legal/*` : CGU/Politique
- `/health` : Health check

## Architecture frontend

### Structure des dossiers

```
arkive-mobile/
├── src/
│   ├── components/      # Composants réutilisables
│   ├── contexts/        # Contextes React
│   ├── navigation/      # Configuration navigation
│   ├── screens/         # Écrans
│   ├── services/        # Services (API)
│   ├── types/           # Types TypeScript
│   └── utils/           # Utilitaires
└── docs/                # Documentation
```

### Navigation

- **Stack Navigator** : Navigation principale
- **Tab Navigator** : Navigation par onglets (Home, Categories, Favorites, Settings)

### Contextes

- **AuthContext** : Authentification et session
- **ThemeContext** : Gestion thème (light/dark/auto)
- **ModalsContext** : Modals et toasts

## Sécurité

### Authentification

- **JWT Tokens** : Tokens signés (expiration 7 jours)
- **Passwords hashés** : bcrypt avec salt rounds 10
- **Middleware auth** : Protection de toutes les routes sensibles

### Stockage

- **Bucket privé** : Scaleway bucket 100% privé
- **Signed URLs** : URLs temporaires avec expiration (1h)
- **RGPD compliant** : Données stockées en France

## Scalabilité

### Backend

- **Traitement asynchrone** : BullMQ permet traitement parallèle
- **Workers multiples** : Possibilité d'ajouter plusieurs workers
- **Base de données** : PostgreSQL scalable
- **Cache** : Redis pour cache et queue

### Frontend

- **Optimistic updates** : Mise à jour UI immédiate
- **Pull-to-refresh** : Refresh manuel des données
- **Auto-refresh** : Refresh automatique au retour sur écran

## Monitoring

### Logs

- **Backend** : Logs console (à améliorer avec Sentry)
- **Frontend** : Logs Expo DevTools

### Métriques

- **Health check** : `/health` endpoint
- **Queue monitoring** : BullMQ events
- **Erreurs** : Try/catch avec logs

## Déploiement

### Backend

- **Plateforme** : Railway
- **Environnements** : Test + Production
- **CI/CD** : GitHub Actions (à configurer)

### Frontend

- **Build** : EAS Build (Expo Application Services)
- **Distribution** : App Store + Google Play
- **Environnements** : Development, Preview, Production

---

**Voir aussi** :
- [Guide de démarrage](01-getting-started.md)
- [Référence API](03-api-reference.md)
- [Guide de déploiement](04-deployment.md)




