# Décisions ARKIVE

Index des décisions techniques et product prises pour ARKIVE.

## Vue d'ensemble

Ce document référence toutes les décisions majeures prises lors du développement d'ARKIVE, avec leurs justifications et alternatives considérées.

## Décisions techniques

### Stack

- **Backend** : Node.js + Express + TypeScript
- **Frontend** : React Native + Expo + TypeScript
- **Base de données** : PostgreSQL + Prisma
- **Queue** : BullMQ + Redis
- **Stockage** : Scaleway Object Storage

### Services externes

- **OCR** : Google Cloud Vision API
- **Classification IA** : OpenAI GPT-4o Mini
- **Stockage** : Scaleway Object Storage

### Architecture

- **Traitement** : Asynchrone avec BullMQ
- **Authentification** : JWT tokens
- **Sécurité** : Signed URLs, bucket privé

## Décisions product

### UX/Design

- **Style** : Minimaliste avec touches de couleur
- **Navigation** : Tab Navigator
- **Mode sombre** : Light/Dark/Auto

### Fonctionnalités

- **Multi-pages** : JPG séparés (pas PDF natif)
- **Import galerie** : Preview simple (pas scan pro)
- **Limite pages** : 50-100 pages par document

## Détails complets

Pour toutes les décisions détaillées avec justifications et alternatives, voir [ARKIVE-DECISIONS.md](../../arkive-mobile/docs/archive/ARKIVE-DECISIONS.md) (archivé).

---

**Dernière mise à jour** : Décembre 2024




