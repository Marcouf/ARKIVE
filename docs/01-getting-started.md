# Guide de démarrage rapide

Ce guide vous permettra de configurer et lancer ARKIVE en local en moins de 15 minutes.

## 📋 Prérequis

Avant de commencer, assurez-vous d'avoir installé :

- **Node.js** 20+ ([télécharger](https://nodejs.org/))
- **Docker Desktop** ([télécharger](https://www.docker.com/products/docker-desktop))
- **Git** ([télécharger](https://git-scm.com/))
- **Expo CLI** (sera installé automatiquement)

### Comptes requis

- **Google Cloud** : Pour l'API Vision (OCR)
- **OpenAI** : Pour l'API GPT-4o Mini (classification)
- **Scaleway** : Pour le stockage Object Storage

## 🚀 Installation

### Étape 1 : Cloner les repositories

```bash
# Si vous n'avez pas encore cloné
git clone git@github.com:Marcouf/arkive-backend.git
git clone git@github.com:Marcouf/arkive-mobile.git
```

### Étape 2 : Configuration Backend

```bash
cd arkive-backend

# Installer les dépendances
npm install

# Démarrer PostgreSQL et Redis via Docker
docker-compose up -d

# Vérifier que les services sont démarrés
docker-compose ps
```

**Configuration des variables d'environnement** :

```bash
# Créer le fichier .env
cp .env.example .env

# Éditer .env avec vos valeurs
nano .env  # ou votre éditeur préféré
```

Variables minimales requises :

```env
# Database
DATABASE_URL=postgresql://postgres:postgres@localhost:5432/arkive

# Redis
REDIS_URL=redis://localhost:6379

# OpenAI
OPENAI_API_KEY=sk-proj-...

# Google Cloud Vision
GOOGLE_APPLICATION_CREDENTIALS=./google-credentials.json

# Scaleway Object Storage
SCALEWAY_ACCESS_KEY=SCW...
SCALEWAY_SECRET_KEY=...
SCALEWAY_BUCKET_NAME=arkive-documents-dev
SCALEWAY_ENDPOINT=https://s3.fr-par.scw.cloud
SCALEWAY_REGION=fr-par

# Authentication
JWT_SECRET=votre_secret_super_securise_ici

# Server
PORT=3000
NODE_ENV=development
```

**Initialiser la base de données** :

```bash
# Générer le client Prisma
npm run db:generate

# Appliquer les migrations
npm run db:migrate

# (Optionnel) Seed la base avec des données de test
npm run seed
```

**Démarrer le serveur** :

```bash
npm run dev
```

Le serveur devrait démarrer sur `http://localhost:3000`

**Vérifier que ça fonctionne** :

```bash
curl http://localhost:3000/health
# Devrait retourner : {"status":"ok","timestamp":"..."}
```

### Étape 3 : Configuration Frontend

```bash
cd arkive-mobile

# Installer les dépendances
npm install

# (Optionnel) Installer Expo CLI globalement
npm install -g expo-cli
```

**Configuration des variables d'environnement** :

Créer un fichier `.env` à la racine de `arkive-mobile/` :

```env
EXPO_PUBLIC_API_URL=http://localhost:3000
```

**Démarrer l'application** :

```bash
# Démarrer Expo
npx expo start

# Ou avec options spécifiques
npx expo start --ios      # iOS Simulator
npx expo start --android  # Android Emulator
npx expo start --web      # Navigateur web
```

## ✅ Vérification

### Backend

1. **Health check** : `curl http://localhost:3000/health`
2. **Base de données** : `docker-compose ps` (postgres et redis doivent être "Up")
3. **Logs** : Vérifier les logs du serveur pour d'éventuelles erreurs

### Frontend

1. **Expo DevTools** : Devrait s'ouvrir automatiquement dans le navigateur
2. **QR Code** : Scanner avec l'app Expo Go sur votre téléphone
3. **Connexion** : L'app devrait se connecter au backend local

## 🧪 Premier test

1. **Créer un compte** : Dans l'app, aller sur "S'inscrire"
2. **Se connecter** : Utiliser les identifiants créés
3. **Scanner un document** : Utiliser le bouton "+" pour scanner
4. **Vérifier le traitement** : Le document devrait être traité automatiquement (OCR + classification)

## 🐛 Problèmes courants

### Backend ne démarre pas

- **Port 3000 déjà utilisé** : Changer `PORT` dans `.env`
- **Docker non démarré** : Vérifier `docker-compose ps`
- **Variables d'environnement manquantes** : Vérifier `.env`

### Frontend ne se connecte pas au backend

- **URL incorrecte** : Vérifier `EXPO_PUBLIC_API_URL` dans `.env`
- **Backend non démarré** : Vérifier que le backend tourne sur le port 3000
- **Réseau** : Sur téléphone physique, utiliser l'IP locale (ex: `http://192.168.1.13:3000`)

### Base de données vide

- **Migrations non appliquées** : Exécuter `npm run db:migrate`
- **Seed non exécuté** : Exécuter `npm run seed`

## 📚 Prochaines étapes

- Lire [Architecture du système](02-architecture.md)
- Consulter [Référence API](03-api-reference.md)
- Voir [Guide de déploiement](04-deployment.md)

## 🆘 Besoin d'aide ?

- Consulter [Dépannage](06-troubleshooting.md) (à venir)
- Vérifier les logs : `docker-compose logs -f` (backend)
- Ouvrir une issue sur GitHub

---

**Temps estimé** : 15 minutes  
**Dernière mise à jour** : Décembre 2024




