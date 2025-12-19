# ARKIVE

**Application mobile de gestion et numérisation de documents avec IA**

ARKIVE est une application mobile permettant de scanner, organiser et rechercher vos documents administratifs grâce à l'intelligence artificielle.

## 🚀 Démarrage rapide

### Prérequis

- Node.js 20+
- Docker (pour PostgreSQL et Redis)
- Expo CLI (pour le frontend mobile)
- Compte Google Cloud (pour OCR)
- Compte OpenAI (pour la classification IA)
- Compte Scaleway (pour le stockage)

### Installation en 3 étapes

```bash
# 1. Backend
cd arkive-backend
npm install
docker-compose up -d
cp .env.example .env  # Configurer les variables
npm run dev

# 2. Frontend
cd arkive-mobile
npm install
npx expo start

# 3. Vérifier que tout fonctionne
curl http://localhost:3000/health
```

📖 **Guide complet** : Voir [docs/01-getting-started.md](docs/01-getting-started.md)

## 📁 Structure du projet

```
ARKIVE/
├── arkive-backend/          # API Node.js + Express + TypeScript
│   ├── src/                 # Code source backend
│   ├── prisma/              # Schéma base de données
│   └── docs/                # Documentation backend
│
├── arkive-mobile/           # App React Native + Expo
│   ├── src/                 # Code source frontend
│   └── docs/                # Documentation frontend
│
└── docs/                     # Documentation commune
    ├── 01-getting-started.md
    ├── 02-architecture.md
    ├── 03-api-reference.md
    └── ...
```

## 📚 Documentation

### Pour démarrer
- [Guide de démarrage rapide](docs/01-getting-started.md) - Installation complète
- [Architecture du système](docs/02-architecture.md) - Vue d'ensemble technique

### Références
- [Référence API](docs/03-api-reference.md) - Toutes les routes API
- [Guide de déploiement](docs/04-deployment.md) - Déployer en production

### Développement
- [Guide de contribution](docs/05-contributing.md) - Standards et processus (à venir)
- [Dépannage](docs/06-troubleshooting.md) - Solutions aux problèmes courants (à venir)

### Documentation par projet
- [Backend](arkive-backend/README.md) - Documentation backend complète
- [Frontend](arkive-mobile/README.md) - Documentation frontend complète

## 🛠️ Stack technique

### Backend
- **Runtime** : Node.js 20+ avec TypeScript
- **Framework** : Express.js
- **Base de données** : PostgreSQL 16 (via Docker)
- **ORM** : Prisma
- **Queue** : BullMQ + Redis
- **Stockage** : Scaleway Object Storage (S3-compatible)

### Frontend
- **Framework** : React Native 0.81.5
- **Plateforme** : Expo SDK 54
- **Navigation** : React Navigation 7
- **Langage** : TypeScript 5.9

### Services externes
- **OCR** : Google Cloud Vision API
- **Classification IA** : OpenAI GPT-4o Mini
- **Stockage** : Scaleway Object Storage

## 🎯 Fonctionnalités principales

- ✅ **Scan professionnel** : Détection automatique des bords, correction perspective
- ✅ **OCR automatique** : Extraction de texte depuis les images
- ✅ **Classification IA** : Catégorisation automatique des documents
- ✅ **Recherche intelligente** : Recherche par titre, OCR, catégorie
- ✅ **Multi-pages** : Support jusqu'à 24 pages par document
- ✅ **Mode sombre** : Thème adaptatif (light/dark/auto)
- ✅ **Synchronisation cloud** : Stockage sécurisé avec signed URLs

## 🔗 Liens utiles

- **Backend GitHub** : [Marcouf/arkive-backend](https://github.com/Marcouf/arkive-backend)
- **Frontend GitHub** : [Marcouf/arkive-mobile](https://github.com/Marcouf/arkive-mobile)
- **Scaleway Console** : [Object Storage](https://console.scaleway.com/object-storage)
- **Google Cloud Console** : [Vision API](https://console.cloud.google.com/apis/library/vision.googleapis.com)
- **OpenAI Dashboard** : [API Keys](https://platform.openai.com/api-keys)

## 📊 Statut du projet

- **Version actuelle** : 1.0.0
- **Build iOS** : 2 (prochain : 3)
- **Version Code Android** : 1 (prochain : 2)
- **Statut** : Corrections beta terminées, en attente validation Apple
- **Prochaine étape** : Corrections App Store + resoumission TestFlight

### Fonctionnalités implémentées

- ✅ **MVP 100%** complété
- ✅ **Corrections beta** terminées (95%)
- ✅ **Fonctionnalités RGPD** complètes (export, suppression, audit)
- ✅ **Gestion profil** complète (édition, photo, mot de passe)
- ✅ **Multi-langue** (FR/EN)
- ✅ **Backend déployé** sur Railway
- ✅ **Builds EAS** créés (iOS + Android)
- ⚠️ **TestFlight** : En attente validation Apple

Voir [docs/roadmap/index.md](docs/roadmap/index.md) pour la roadmap complète.

## 🤝 Contribution

Voir [docs/05-contributing.md](docs/05-contributing.md) pour les guidelines de contribution (à venir).

## 📝 Licence

[À définir]

---

**Dernière mise à jour** : Décembre 2024




