# Friendzy — Architecture technique complète (v1)

## 1) Vision produit et principes d’architecture

Friendzy est une plateforme de rencontres amicales (mobile + web) orientée interaction humaine, avec un **parcours fluide type swipe**, des **suggestions intelligentes** basées sur les affinités, et un **chat temps réel** sécurisé.

Principes directeurs:
- **API-first**: backend centralisé exposant des endpoints REST versionnés (`/api/v1`).
- **Temps réel ciblé**: Socket.io pour chat, statut de présence, notifications temps réel essentielles.
- **Séparation claire des responsabilités**: modules backend (`auth`, `users`, `matching`, `chat`, `discovery`, `moderation`).
- **Scalabilité pragmatique**: monorepo modulaire avec services découplables ultérieurement.
- **Privacy & safety by design**: consentement, minimisation des données, signalement et modération.

---

## 2) Architecture globale (monorepo)

```text
friendzy/
  apps/
    mobile/                 # React Native (Expo)
    web/                    # React.js (Vite + TypeScript)
    backend/                # Node.js + Express + Socket.io
  packages/
    shared-types/           # Types TS partagés (DTO, events, enums)
    ui-kit/                 # Composants UI partagés web/mobile (optionnel)
    eslint-config/          # Config qualité commune
  docs/
    api/                    # OpenAPI, collections Postman
    architecture/           # ADR, diagrammes
  infra/
    docker/                 # Dockerfiles, compose
    ci/                     # Pipelines CI/CD
```

### Pourquoi ce choix
- Permet de **livrer vite** (code partagé) tout en gardant la possibilité de sortir des services séparés plus tard.
- Réduit les divergences entre web/mobile (types, règles métiers, validation).

---

## 3) Frontend

### 3.1 Mobile (React Native + Expo)
- Navigation: `@react-navigation/native` (stacks + tabs).
- Gestion d’état: Zustand (UI state) + TanStack Query (server state).
- Auth: stockage sécurisé token (`expo-secure-store`).
- Swipe: `react-native-deck-swiper` ou implémentation Reanimated + Gesture Handler.
- Chat: Socket.io client + cache local des conversations.
- Stories/feed: player média optimisé, préchargement.

### 3.2 Web (React + Vite + TypeScript)
- Routing: React Router.
- Data fetching: TanStack Query.
- UI: design system (Tailwind + composants).
- Temps réel: Socket.io client (chat + notifications).

### 3.3 Contrats frontend/backend
- DTO partagés via `packages/shared-types`.
- Validation côté client (UX) + côté serveur (sécurité) via schémas Zod/Joi.

---

## 4) Backend (Node.js + Express)

### 4.1 Modules backend
- `auth`: email/password, JWT access/refresh, OAuth Google.
- `users`: profil, intérêts, médias, confidentialité.
- `matching`: swipe like/skip, scoring, création de match bilatéral.
- `discovery`: recommandations personnalisées, filtres distance/âge/intérêts.
- `chat`: conversations, messages, accusés de réception.
- `notifications`: push/mobile + in-app.
- `moderation`: signalements, blocage, flags de contenu.
- `media`: upload signé Cloudinary/Firebase Storage.

### 4.2 Couche technique
- Express + middlewares sécurité (`helmet`, `cors`, `rate-limit`).
- Validation requêtes (Joi/Zod).
- Auth JWT (access court + refresh long) + rotation refresh token.
- Socket.io namespace (`/chat`, `/presence`).
- Observabilité: logs structurés (Pino), traces, métriques.

### 4.3 Pattern recommandé
- Structure par feature:
  - `routes`
  - `controller`
  - `service`
  - `repository`
  - `model`
  - `validator`
- Permet tests ciblés et refactor facilité.

---

## 5) Données & MongoDB

### 5.1 Collections principales
- `users`
- `profiles`
- `interests`
- `swipes`
- `matches`
- `conversations`
- `messages`
- `stories`
- `notifications`
- `reports`
- `blocks`

### 5.2 Schéma logique simplifié
- `users`: identité, auth providers, statut, rôles, flags sécurité.
- `profiles`: bio, photos/vidéos, localisation approximative, préférences.
- `swipes`: `fromUserId`, `toUserId`, `action` (`like|skip`), timestamp.
- `matches`: paire utilisateur, score compatibilité, état du match.
- `conversations/messages`: thread par match, historique paginé.

### 5.3 Index recommandés
- `profiles.location` en `2dsphere` pour recherche géo.
- `swipes` index composé (`fromUserId`, `toUserId`) unique.
- `matches` index composé triable (`users`, `updatedAt`).
- `messages` index (`conversationId`, `createdAt`).

---

## 6) Matching & recommandations

### 6.1 Pipeline de matching
1. L’utilisateur swipe `like/skip`.
2. Si `like`, vérification d’un like inverse existant.
3. Si réciprocité: création `match` + conversation + notification.

### 6.2 Scoring d’affinité (v1)
Score pondéré:
- intérêts communs (40%)
- proximité géographique (30%)
- activité récente (20%)
- compatibilité préférences (10%)

### 6.3 Suggestions intelligentes (v1)
- Exclusion: déjà swipés, bloqués, signalés.
- Filtrage: distance max, langue, tranche d’âge.
- Ranking: score + diversité (éviter profils trop similaires).

---

## 7) Temps réel, chat et notifications

### 7.1 Socket.io events
- `chat:join_conversation`
- `chat:message_send`
- `chat:message_new`
- `chat:typing`
- `presence:update`
- `notification:new`

### 7.2 Fiabilité
- ACK côté serveur pour émission message.
- idempotency key pour éviter doublons.
- fallback REST si socket indisponible.

### 7.3 Notifications
- Mobile: FCM/APNs via service unifié.
- Web: in-app + web push (optionnel).

---

## 8) Sécurité & conformité

- Hash mot de passe: Argon2/Bcrypt.
- JWT signés, refresh tokens stockés en hash.
- Rate limiting (auth, swipes, chat spam).
- Validation stricte inputs + sanitization.
- Chiffrement transport TLS partout.
- Signalement utilisateur + workflow de modération.
- Outils anti-abus: blocage, mute, soft-ban.
- RGPD-like:
  - export des données
  - suppression compte
  - journal consentement

---

## 9) API REST (v1) — structure

### Auth
- `POST /api/v1/auth/register`
- `POST /api/v1/auth/login`
- `POST /api/v1/auth/google`
- `POST /api/v1/auth/refresh`
- `POST /api/v1/auth/logout`

### User/Profile
- `GET /api/v1/users/me`
- `PATCH /api/v1/users/me`
- `POST /api/v1/users/me/media/upload-signature`
- `GET /api/v1/users/:id/profile`

### Discovery/Matching
- `GET /api/v1/discovery/cards`
- `POST /api/v1/swipes`
- `GET /api/v1/matches`

### Chat
- `GET /api/v1/conversations`
- `GET /api/v1/conversations/:id/messages`
- `POST /api/v1/conversations/:id/messages`

### Safety
- `POST /api/v1/reports`
- `POST /api/v1/blocks/:userId`
- `DELETE /api/v1/blocks/:userId`

---

## 10) UX/UI (mobile-first)

- Onboarding court (profil + intérêts + distance).
- Swipe card avec animations fluides (60fps visé).
- Écran match célébration + CTA “Envoyer un message”.
- Chat épuré avec réponses rapides.
- Stories/feed interactif pour favoriser l’expression personnelle.

---

## 11) Qualité, tests, CI/CD

### Tests backend
- Unit: services (matching score, auth).
- Integration: API routes + Mongo memory server.
- E2E: flux clé (register -> swipe -> match -> chat).

### Tests frontend
- Unit: hooks/components critiques.
- E2E mobile/web (Playwright/Detox selon priorités).

### CI/CD
- Lint + test + build sur PR.
- Déploiement staging automatique.
- Vérifications sécurité dépendances (SCA).

---

## 12) Plan d’implémentation par étapes

1. **Foundation**: monorepo, auth, profils, upload média.
2. **Discovery/Swipe**: cartes, filtres, swipes persistants.
3. **Matching**: réciprocité + création conversation.
4. **Chat temps réel**: Socket.io + notifications.
5. **Stories + feed**: contenus photos/vidéos.
6. **Safety**: report/block + modération basique.
7. **Optimisation**: perf, analytics, tuning recommandation.

---

## 13) MVP vs V2

### MVP (objectif 8–12 semaines)
- Auth email+Google
- Profil complet + médias
- Swipe + match
- Chat texte temps réel
- Géolocalisation + filtre distance
- Report/block

### V2
- Recommandation ML plus fine
- Appels audio/vidéo
- Vérification profil avancée
- Gamification sociale

---

## 14) Stack finale recommandée

- **Frontend mobile**: React Native (Expo), TypeScript, TanStack Query, Zustand.
- **Frontend web**: React + Vite, TypeScript, Tailwind.
- **Backend**: Node.js, Express, TypeScript, Socket.io.
- **DB**: MongoDB + Mongoose.
- **Auth**: JWT + OAuth Google.
- **Media**: Cloudinary (signed uploads).
- **Infra**: Docker, GitHub Actions, staging sur Render/Railway/Fly.

Cette architecture est prête pour démarrer immédiatement la phase 2: mise en place du backend API + base de données.


---

## 15) Comment essayer l’app (local)

> ⚠️ **État actuel du repo**: pour le moment, ce document décrit l’architecture cible. Le code applicatif Friendzy (apps `mobile/web/backend`) n’est pas encore implémenté dans ce dépôt, donc il n’est pas possible de lancer l’app immédiatement.

Dès que la phase 2 (implémentation backend + frontend) est committée, voici le flux recommandé pour tester localement:

### 15.1 Prérequis
- Node.js 20+
- pnpm 9+
- Docker + Docker Compose
- Compte MongoDB local (ou service Docker)
- Compte Cloudinary (variables d’environnement)
- Expo Go (mobile) ou simulateur iOS/Android

### 15.2 Variables d’environnement (exemples)
Backend (`apps/backend/.env`):
- `PORT=4000`
- `MONGODB_URI=mongodb://localhost:27017/friendzy`
- `JWT_ACCESS_SECRET=...`
- `JWT_REFRESH_SECRET=...`
- `GOOGLE_CLIENT_ID=...`
- `GOOGLE_CLIENT_SECRET=...`
- `CLOUDINARY_CLOUD_NAME=...`
- `CLOUDINARY_API_KEY=...`
- `CLOUDINARY_API_SECRET=...`

Web (`apps/web/.env`):
- `VITE_API_URL=http://localhost:4000/api/v1`
- `VITE_SOCKET_URL=http://localhost:4000`

Mobile (`apps/mobile/.env`):
- `EXPO_PUBLIC_API_URL=http://localhost:4000/api/v1`
- `EXPO_PUBLIC_SOCKET_URL=http://localhost:4000`

### 15.3 Lancement local (quand le code sera présent)
```bash
# 1) installer les dépendances
pnpm install

# 2) démarrer MongoDB/Redis (si utilisés)
docker compose up -d mongodb

# 3) démarrer le backend
pnpm --filter backend dev

# 4) démarrer le web
pnpm --filter web dev

# 5) démarrer le mobile
pnpm --filter mobile dev
```

### 15.4 Vérifications rapides
- API health: `GET http://localhost:4000/health`
- Web: ouvrir `http://localhost:5173`
- Mobile: scanner le QR Expo
- Socket.io: vérifier la connexion au namespace `/chat`

### 15.5 Scénario manuel de test MVP
1. Créer 2 comptes (A et B).
2. Compléter profils (photo, bio, intérêts, localisation).
3. Depuis A: like B.
4. Depuis B: like A (=> match attendu).
5. Ouvrir conversation et envoyer des messages en temps réel.
6. Tester report/block depuis un des profils.

### 15.6 Si tu veux “essayer maintenant”
La prochaine étape est de générer la base exécutable (backend Express + Mongo + auth + web minimal + app Expo minimale). Après ça, tu pourras lancer les commandes ci-dessus et tester immédiatement le flux d’inscription, swipe, match et chat.


### 15.7 Aperçu visuel immédiat (démo UI)
Si tu veux voir le look & feel tout de suite, une preview statique est disponible ici:
- `docs/friendzy-preview.html`
- Instructions de lancement: `docs/friendzy-preview-README.md`
