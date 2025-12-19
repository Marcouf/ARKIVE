# Référence API

Référence complète de l'API REST ARKIVE.

## Base URL

**Local** : `http://localhost:3000`  
**Test** : `https://arkive-backend-test.up.railway.app`  
**Production** : `https://arkive-backend-production.up.railway.app`

## Authentification

Toutes les routes protégées nécessitent un token JWT dans le header `Authorization`.

**Format** : `Authorization: Bearer <token>`

**Expiration** : 7 jours

## Routes

### Health Check

#### GET /health

Vérifie que le serveur est opérationnel.

**Réponse** :
```json
{
  "status": "ok",
  "timestamp": "2024-12-XX..."
}
```

---

### Authentification

#### POST /auth/register

Inscription d'un nouvel utilisateur.

**Body** :
```json
{
  "email": "user@example.com",
  "password": "password123",
  "name": "John Doe"
}
```

**Réponse** :
```json
{
  "success": true,
  "token": "eyJhbGc...",
  "user": { "id": "...", "email": "...", "name": "...", "role": "USER" }
}
```

#### POST /auth/login

Connexion d'un utilisateur.

**Body** :
```json
{
  "email": "user@example.com",
  "password": "password123"
}
```

**Réponse** : Identique à `/auth/register`

#### GET /auth/me

Récupère l'utilisateur connecté.

**Headers** : `Authorization: Bearer <token>`

**Réponse** :
```json
{
  "success": true,
  "user": {
    "id": "...",
    "email": "...",
    "firstName": "...",
    "lastName": "...",
    "profilePhotoUrl": "...",
    "legalAcceptancePending": false,
    ...
  }
}
```

#### POST /auth/change-password

Change le mot de passe.

**Body** :
```json
{
  "currentPassword": "...",
  "newPassword": "..."
}
```

#### PUT /auth/profile

Met à jour le profil utilisateur.

**Body** :
```json
{
  "firstName": "...",
  "lastName": "...",
  "phone": "...",
  ...
}
```

#### POST /auth/profile/photo

Upload une photo de profil.

**Content-Type** : `multipart/form-data`

#### DELETE /auth/profile/photo

Supprime la photo de profil.

#### GET /auth/export-data

Exporte toutes les données utilisateur (RGPD Article 15).

#### DELETE /auth/account

Supprime complètement le compte et toutes les données (RGPD Article 17).

**Voir** : [Documentation complète](../arkive-backend/docs/api/authentication.md)

---

### Documents

#### GET /documents

Liste tous les documents avec pagination.

**Query Parameters** :
- `page` (number, default: 1)
- `limit` (number, default: 10, max: 100)
- `categoryId` (string, optional)
- `subcategoryId` (string, optional)

**Réponse** :
```json
{
  "success": true,
  "documents": [...],
  "pagination": { "page": 1, "limit": 10, "total": 42, "totalPages": 5 }
}
```

#### GET /documents/:id

Récupère un document spécifique.

**Réponse** :
```json
{
  "success": true,
  "document": {
    "id": "...",
    "title": "...",
    "status": "READY",
    "metadata": [...]
  }
}
```

#### POST /documents/upload

Upload un ou plusieurs documents.

**Content-Type** : `multipart/form-data`

**Body** :
- `files` (array, max: 24 pages)

**Réponse** :
```json
{
  "success": true,
  "status": "processing",
  "documentId": "...",
  "message": "3 page(s) uploaded successfully",
  "pagesCount": 3
}
```

#### PUT /documents/:id

Modifie un document.

**Body** :
```json
{
  "title": "Nouveau titre",
  "categoryId": "...",
  "subcategoryId": "...",
  "summary": "..."
}
```

#### PATCH /documents/:id/favorite

Toggle le statut favori.

**Body** :
```json
{
  "isFavorite": true
}
```

#### DELETE /documents/:id

Supprime un document.

**Voir** : [Documentation complète](../arkive-backend/docs/api/documents.md)

---

### Catégories

#### GET /categories

Récupère toutes les catégories avec sous-catégories.

**Réponse** :
```json
{
  "success": true,
  "categories": [
    {
      "id": "...",
      "name": "SANTÉ",
      "subcategories": [...]
    }
  ]
}
```

**Voir** : [Documentation complète](../arkive-backend/docs/api/categories.md)

---

### Légal

#### GET /legal/current

Récupère la version actuelle des CGU/Politique.

#### POST /legal/accept

Accepte les versions actuelles des CGU et Politique.

**Body** :
```json
{
  "cguVersion": 1,
  "privacyVersion": 1,
  "ipAddress": "..." // optionnel
}
```

**Voir** : [Documentation complète](../arkive-backend/docs/api/legal.md)

---

## Codes d'erreur

- `200 OK` : Succès
- `400 Bad Request` : Requête invalide
- `401 Unauthorized` : Token invalide ou manquant
- `404 Not Found` : Ressource non trouvée
- `500 Internal Server Error` : Erreur serveur

## Format des réponses

### Succès

```json
{
  "success": true,
  "data": { ... }
}
```

### Erreur

```json
{
  "success": false,
  "error": "Message d'erreur"
}
```

## Pagination

Les routes avec pagination retournent :

```json
{
  "data": [...],
  "pagination": {
    "page": 1,
    "limit": 10,
    "total": 42,
    "totalPages": 5
  }
}
```

## Signed URLs

Les URLs de fichiers dans les réponses sont automatiquement converties en signed URLs Scaleway avec expiration de 1h.

---

### Audit (Admin uniquement)

#### GET /audit/logs

Récupère les logs d'audit avec pagination et filtres.

**Query Parameters** :
- `page`, `limit`, `userId`, `action`, `startDate`, `endDate`

**Voir** : [Documentation complète](../arkive-backend/docs/api/audit.md)

---

**Voir aussi** :
- [Routes Authentification](../arkive-backend/docs/api/authentication.md)
- [Routes Documents](../arkive-backend/docs/api/documents.md)
- [Routes Catégories](../arkive-backend/docs/api/categories.md)
- [Routes Légales](../arkive-backend/docs/api/legal.md)
- [Routes Audit](../arkive-backend/docs/api/audit.md)




