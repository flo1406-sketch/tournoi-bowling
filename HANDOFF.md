# 🤝 Handoff Document — Tournoi du Bowling (Vibecodé par Bergamote)

Ce document sert de passation de pouvoir entre agents IA (ou développeurs) pour le projet **Tournoi du Bowling**. Il résume l'état actuel, l'architecture, les règles métier et la feuille de route.

---

## 📋 1. Contexte du Projet
Application web de gestion de **tournois de fléchettes**.
- **Origine** : Créé pour le Bowling Limoges Nord, mais conçu pour être adapté à d'autres clubs (personnalisation du logo et du titre intégrée).
- **Signature** : "Vibecodé par Bergamote 🍋" (présent dans le footer).
- **Thème visuel** : Sombre, ambiance bowling avec des accents néon cyan (`#00f3ff`) et rose (`#ff007a`).
- **Public** : Organisation sur tablette (organisateurs, protégé par mot de passe) et mobile (joueurs via QR Code, public).

## 🏗️ 2. Stack Technique & État Actuel

Le projet est une **application React moderne** construite avec :
- **React 18** + **TypeScript** (fichiers `.tsx`).
- **Vite** pour le bundling.
- **Tailwind CSS** pour le style.
- **Zustand** pour la gestion de l'état global (avec middleware `persist` pour le `localStorage`).
- **React Router DOM** pour la navigation.
- **Supabase** (PostgreSQL + Realtime) pour la synchronisation multi-appareils.
- **qrcode.react** pour générer les QR codes.
- **Vercel** pour l'hébergement en production.

### Ce qui est FAIT (et fonctionnel) :
- [x] Architecture modulaire (pages, composants, store, utils).
- [x] **Personnalisation** : Le titre, le sous-titre et le logo peuvent être modifiés directement depuis l'interface (Navbar).
- [x] **Protection par mot de passe** : Un composant `AuthGate` bloque l'accès aux pages d'administration (le mot de passe est actuellement en dur dans le code).
- [x] Gestion des joueurs, génération des poules et des tableaux finaux.
- [x] **Format Poules (4x4)** : Option pour qualifier 4 joueurs par poule (16 joueurs).
- [x] **Arbre parfait 16 joueurs** : L'algorithme `buildPoolAwareSlots` gère spécifiquement le croisement 1er vs 4e et 2e vs 3e sans intra-poule.
- [x] **Match pour la 3ème place (Petite Finale)** généré pour le tableau principal.
- [x] **Synchronisation Supabase Realtime** : Scores saisis sur mobile = mise à jour instantanée sur la tablette.
- [x] **Système de QR Codes** : Génération par poule ET par match de phase finale (y compris les QR codes pour les matchs sur cibles).
- [x] **Vues "Contrôle Cibles"** : Vues optimisées pour la projection (colonnes par cible, file d'attente, saisie verticale).
- [x] **Affectation automatique intelligente** : L'algorithme calcule toutes les affectations en mémoire (batch) pour éviter les bugs d'asynchronisme. Il respecte l'équité entre les poules et évite de faire jouer un joueur deux fois d'affilée.
- [x] **Export / Import JSON** : Sauvegarde complète et restauration du tournoi.

---

## ⚠️ 3. RÈGLES MÉTIER CRITIQUES

1. **Tournoi individuel** : On parle de "Joueurs", jamais d'"Équipes" ou de "Doublettes".
2. **Aucun match nul** : Aux fléchettes, on ne fait pas de nul. Le score identique est bloqué.
3. **Numérotation des joueurs** : Le numéro (`#1`, `#2`...) est **dérivé de l'index** du joueur dans le tableau `teams`.
4. **Croisement Inter-Poules** : Pour un tableau de 16 joueurs (4 poules de 4), l'arbre est généré spécifiquement pour éviter les rencontres intra-poule au premier tour. (1er A vs 4e B, 2e C vs 3e D, etc.).
5. **Cibles dynamiques** : On peut ajouter/supprimer/renommer des cibles. Chaque cible peut avoir une "Poule par défaut".
6. **Sécurité (Auth)** : Les routes `/score/...` sont publiques (pour les joueurs). Toutes les autres routes sont protégées par `AuthGate`.

---

## 📁 4. Structure des Fichiers

```text
tournoi-bowling/
├── vercel.json            # Configuration du routeur Vercel
├── HANDOFF.md             # Ce document
├── package.json           # Script build: "npx tsc && npx vite build" (Important pour Vercel)
├── src/
│   ├── main.tsx           # Point d'entrée
│   ├── App.tsx            # Routeur (intègre AuthGate et sépare les routes publiques)
│   ├── index.css          # Tailwind + classes utilitaires
│   ├── types.ts           # Interfaces TS (Team, Pool, Match, Bracket, Target, TournamentState)
│   ├── lib/
│   │   └── supabase.ts    # Client Supabase (Attention à l'URL sans /rest/v1/)
│   ├── store/
│   │   └── useTournamentStore.ts # Zustand store (actions, state, sync Supabase)
│   ├── utils/
│   │   └── tournamentLogic.ts # Algorithme de classement, croisement d'arbres, stats
│   ├── components/
│   │   ├── Layout.tsx     # Wrapper avec le Footer du Club
│   │   ├── Navbar.tsx     # Header avec Logo et Titre modifiables
│   │   ├── AuthGate.tsx   # Protection par mot de passe (en dur pour l'instant)
│   │   ├── Button.tsx     # Bouton réutilisable
│   │   └── ScoreInput.tsx # Saisie de score robuste
│   └── pages/
│       ├── HomePage.tsx           # Dashboard
│       ├── InscriptionsPage.tsx   # Gestion des joueurs
│       ├── SettingsPage.tsx       # Paramétrage complet
│       ├── PoolsPage.tsx          # Affichage des poules (bascule Classique / Contrôle Cibles)
│       ├── PoolControlRoom.tsx    # Vue colonnes pour les cibles de poules
│       ├── FinalsPage.tsx         # Arbre de tournoi (bascule Arbre / Contrôle Cibles)
│       ├── FinalControlRoom.tsx   # Vue colonnes pour les cibles de finales
│       ├── StatsPage.tsx          # Classement général
│       ├── ScoreEntryPage.tsx     # Saisie mobile via QR Code (Poules)
│       └── ScoreEntryFinalPage.tsx # Saisie mobile via QR Code (Finales)

🛠️ 5. Configuration Supabase & Déploiement
Script SQL (à exécuter dans Supabase)
create table if not exists tournament_sync (
  id text primary key default 'current_tournament',
  state jsonb not null,
  updated_at timestamp with time zone default timezone('utc'::text, now())
);

alter publication supabase_realtime add table tournament_sync;
alter table tournament_sync enable row level security;

create policy "Enable read access for all" on tournament_sync for select using (true);
create policy "Enable insert/update for all" on tournament_sync for all using (true) with check (true);

⚠️ Notes importantes sur le déploiement (Vercel)

    Build Command : Dans package.json, le script build doit utiliser npx tsc && npx vite build. Cela contourne une erreur de permission (Permission denied) que Vercel génère parfois avec les binaires locaux.

    CORS / Supabase : Supabase n'a pas de paramètre CORS à configurer. Si des erreurs CORS apparaissent, c'est généralement que l'URL dans supabase.ts est incorrecte ou que le cache du navigateur bloque l'appel.

    Mot de passe : Pour le moment, le mot de passe de l'AuthGate est en dur dans le code. Une tentative d'utiliser une API Serverless Vercel (/api/auth) a échoué (écran bleu), c'est pourquoi la solution en dur a été conservée.

🚀 6. ROADMAP : Futurs Formats de Tournoi

L'organisateur souhaite faire évoluer l'outil pour gérer d'autres formats. Voici comment l'implémenter :
A. Format Suisse

    Principe : Pas d'élimination. À chaque ronde, les joueurs de même score s'affrontent.

    Défi : Coder un algorithme d'appariement (pairing) pour éviter de faire rejouer deux joueurs ensemble.

    Implémentation : Ajouter une option "Format Suisse" dans SettingsPage. Remplacer la génération des poules par une génération de rondes successives.

B. Double Élimination (Winner / Loser Bracket)

    Principe : Un joueur est éliminé après deux défaites.

    Défi : Gérer l'arbre des perdants (Loser Bracket) qui reçoit les joueurs éliminés du Winner Bracket. Gérer la Grande Finale (le gagnant du Loser doit battre le gagnant du Winner deux fois pour gagner le tournoi).

    Implémentation :

        Modifier le schéma de la base de données pour avoir un tableau unique de matches avec un champ type (winner, loser, final).

        Coder l'algorithme de "drop-down" (faire descendre le perdant du Winner au bon endroit dans le Loser).

        Créer une nouvelle vue DoubleEliminationView.tsx avec deux arbres côte à côte.

C. Architecture multi-formats

    Ajouter une variable tournamentType dans le Store (pools_knockout, swiss, double_elimination).

    Adapter FinalsPage.tsx pour afficher la bonne vue en fonction de ce type.

    