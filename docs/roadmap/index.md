# Roadmap ARKIVE

Roadmap complète du projet ARKIVE.

## Statut actuel

- **Version** : 1.0.0
- **Build iOS** : 2 (prochain : 3)
- **Version Code Android** : 1 (prochain : 2)
- **Statut** : Corrections beta terminées, en attente validation Apple
- **Prochaine étape** : Corrections App Store + resoumission

## Phases

### ✅ Phase 0 : Setup & Architecture (100%)

Infrastructure backend et frontend complète.

### ✅ Phase 1 : Backend Core (100%)

Routes API, services, authentification.

### ✅ Phase 2 : Frontend Core & Auth (100%)

Navigation, écrans, authentification.

### ✅ Phase 2.5 : Finitions MVP (100%)

Mode sombre, skeleton loading, image plein écran, édition, partage.

### ✅ Phase 3 : Corrections avant Beta (95%)

**Corrections critiques** : ✅ Toutes terminées
- ✅ CGU & Politique signature (routes + écran + documents uploadés FR/EN)
- ✅ Supprimer catégorie "autre" double
- ✅ KeyboardAvoidingView EditModal
- ✅ Pull-to-refresh sans skeleton
- ✅ Header Accueil corrigé

**Corrections importantes** : ✅ Presque toutes terminées
- ✅ Documents récents en vertical
- ✅ Partage multi-pages
- ✅ Durée signed URL modifiée (24h/7j)
- ✅ Limite pages : 24 pages (import et scan)
- ✅ Icône filtres changée
- ✅ Compteur sous-catégories supprimé
- ✅ Email domaine support@arkive.app configuré
- ✅ Alerts remplacées par modals custom
- ✅ Swipe actions implémentées
- ✅ Écran prévisualisation scan amélioré
- ✅ Inscription formulaire complet
- ✅ Vérification email implémentée
- ⏭️ Image viewer mode paysage → Post-MVP

**Fonctionnalités RGPD & Compte** : ✅ Toutes terminées
- ✅ Changer de mot de passe
- ✅ Suppression des données (RGPD Article 17)
- ✅ Export des données (RGPD Article 15)
- ✅ Modifier le profil
- ✅ Photo de profil
- ✅ Support multi-langue (FR/EN)
- ✅ Logs d'audit (RGPD Article 32)

### 🟡 Phase 4 : Déploiement MVP (80%)

**Backend** : ✅ Terminé
- ✅ Déployé sur Railway (test + production)
- ✅ Migrations appliquées
- ✅ Variables d'environnement configurées

**Frontend** : 🟡 En cours
- ✅ Builds EAS configurés et testés
- ✅ Build iOS créé (Build 2)
- ✅ Build Android créé (Version Code 1)
- ⚠️ TestFlight : Build soumis mais refusé par Apple (corrections nécessaires)
- 🟡 Google Play : Build créé, paramétrage groupe fermé en cours

**Beta testing** : ⏳ En attente
- ⏳ En attente validation Apple
- ⏳ Groupe fermé Android en préparation

### 📱 Phase 5 : Post-MVP

- Amélioration recherche
- Tags & Favoris
- Notifications push
- Households (foyers partagés)

## Détails complets

Pour la roadmap détaillée complète, voir [ARKIVE-ROADMAP.md](../../arkive-mobile/docs/archive/ARKIVE-ROADMAP.md) (archivé).

---

**Dernière mise à jour** : Décembre 2024

## 📋 Prochaines actions

1. **Corriger les points soulevés par Apple** (rejet TestFlight)
2. **Rebuild iOS** (Build 3)
3. **Resoumettre à Apple** pour TestFlight
4. **Finaliser paramétrage Google Play** groupe fermé
5. **Lancer beta testing** une fois Apple accepté




