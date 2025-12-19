# Guide de déploiement

Guide complet pour déployer ARKIVE en production.

## Vue d'ensemble

ARKIVE est déployé sur :
- **Backend** : Railway (test + production)
- **Frontend** : EAS Build (App Store + Google Play)

## Backend - Railway

### Prérequis

- Compte Railway
- Compte GitHub (pour connexion)
- Variables d'environnement configurées

### Déploiement

1. **Connecter le repository**

   - Aller sur [Railway](https://railway.app)
   - Cliquer sur "New Project"
   - Sélectionner "Deploy from GitHub repo"
   - Choisir `arkive-backend`

2. **Configurer les variables d'environnement**

   Dans Railway → Variables, ajouter :

   ```env
   DATABASE_URL=postgresql://...
   REDIS_URL=redis://...
   OPENAI_API_KEY=sk-proj-...
   GOOGLE_CREDENTIALS_JSON={"type":"service_account",...}
   SCALEWAY_ACCESS_KEY=SCW...
   SCALEWAY_SECRET_KEY=...
   SCALEWAY_BUCKET_NAME=arkive-documents-prod
   SCALEWAY_ENDPOINT=https://s3.fr-par.scw.cloud
   SCALEWAY_REGION=fr-par
   JWT_SECRET=...
   PORT=3000
   NODE_ENV=production
   ```

3. **Ajouter PostgreSQL**

   - Railway → Add Service → PostgreSQL
   - Railway génère automatiquement `DATABASE_URL`

4. **Ajouter Redis**

   - Railway → Add Service → Redis
   - Railway génère automatiquement `REDIS_URL`

5. **Déployer**

   - Railway déploie automatiquement à chaque push sur `main`
   - Vérifier les logs : Railway → Deployments → Logs

### Environnements

**Test** :
- Service : `arkive-backend-test`
- URL : `https://arkive-backend-test.up.railway.app`
- Bucket : `arkive-documents-test`

**Production** :
- Service : `arkive-backend-production`
- URL : `https://arkive-backend-production.up.railway.app`
- Bucket : `arkive-documents-prod`

### Migrations

Les migrations Prisma doivent être appliquées manuellement :

```bash
# Se connecter au service Railway
railway link

# Appliquer les migrations
railway run npx prisma migrate deploy
```

## Frontend - EAS Build

### Prérequis

- Compte Expo
- Compte Apple Developer (iOS) - 99$/an
- Compte Google Play Console (Android) - 25$ one-time

### Configuration EAS

Le fichier `eas.json` contient la configuration des builds :

```json
{
  "build": {
    "development": {
      "developmentClient": true,
      "distribution": "internal",
      "env": {
        "EXPO_PUBLIC_API_URL": "http://192.168.68.120:3000"
      }
    },
    "preview": {
      "ios": {
        "simulator": false,
        "buildConfiguration": "Release",
        "distribution": "store",
        "autoIncrement": true
      },
      "android": {
        "buildType": "apk",
        "distribution": "internal"
      },
      "env": {
        "EXPO_PUBLIC_API_URL": "https://arkive-backend-production.up.railway.app"
      }
    },
    "production": {
      "ios": {
        "simulator": false,
        "buildConfiguration": "Release",
        "distribution": "store",
        "autoIncrement": true
      },
      "android": {
        "buildType": "app-bundle",
        "distribution": "store"
      },
      "env": {
        "EXPO_PUBLIC_API_URL": "https://arkive-backend-production.up.railway.app"
      }
    }
  }
}
```

**Note importante** :
- Le profil `preview` pointe vers le backend **production** (pour que les testeurs gardent leurs données)
- Le profil `development` utilise une IP locale spécifique pour les builds de développement
- Les deux profils `preview` et `production` utilisent le même backend production

### Build iOS

```bash
# Installer EAS CLI
npm install -g eas-cli

# Se connecter
eas login

# Configurer les credentials iOS (première fois)
eas credentials:configure -p ios

# Build preview (TestFlight)
eas build --platform ios --profile preview

# Build production (App Store)
eas build --platform ios --profile production
```

### Build Android

```bash
# Configurer les credentials Android (première fois)
eas credentials:configure -p android

# Build preview (APK pour distribution interne)
eas build --platform android --profile preview

# Build production (AAB pour Google Play)
eas build --platform android --profile production
```

### Distribution

**iOS (TestFlight)** :
1. Build terminé avec profil `preview` ou `production`
2. EAS peut soumettre automatiquement avec `eas submit`
3. Ou télécharger le fichier `.ipa` et uploader manuellement sur App Store Connect

**Android (Google Play)** :
1. Build terminé avec profil `preview` (APK) ou `production` (AAB)
2. Pour `preview`, EAS peut soumettre automatiquement avec `eas submit --profile preview`
3. Pour `production`, télécharger le fichier `.aab` et uploader sur Google Play Console

**Configuration submit** :
- Le profil `preview` Android est configuré pour soumission automatique sur la track "internal"
- Nécessite `google-service-account.json` pour l'automatisation

## Variables d'environnement

### Backend

**Local** :
```env
DATABASE_URL=postgresql://postgres:postgres@localhost:5432/arkive
REDIS_URL=redis://localhost:6379
```

**Railway** :
- Générées automatiquement par Railway (PostgreSQL, Redis)
- À configurer manuellement : API keys, secrets

### Frontend

**Local** :
```env
EXPO_PUBLIC_API_URL=http://localhost:3000
```

**EAS Build** :
- Configurées dans `eas.json` par profil

## Monitoring

### Backend

- **Logs** : Railway → Deployments → Logs
- **Métriques** : Railway Dashboard
- **Health check** : `GET /health`

### Frontend

- **Logs** : Expo DevTools (développement)
- **Crash reports** : Sentry (à configurer)

## Backups

### Base de données

Railway propose des backups automatiques de PostgreSQL. Vérifier dans Railway → PostgreSQL → Backups.

### Fichiers

Les fichiers sont stockés sur Scaleway Object Storage. Scaleway propose des snapshots automatiques.

## Rollback

### Backend

Dans Railway → Deployments, cliquer sur "Redeploy" sur un déploiement précédent.

### Frontend

Les builds EAS sont versionnés. Télécharger un build précédent et le redistribuer.

## Sécurité

### Secrets

- **Jamais** commiter les secrets dans Git
- Utiliser les variables d'environnement Railway
- Utiliser les secrets EAS pour les clés sensibles

### HTTPS

- Railway fournit HTTPS automatiquement
- Les builds EAS utilisent HTTPS par défaut

---

**Voir aussi** :
- [Railway Docs](https://docs.railway.app)
- [EAS Build Docs](https://docs.expo.dev/build/introduction/)
- [Guide de démarrage](01-getting-started.md)




