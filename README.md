# 🎵 BeSound

> BeReal, mais pour la musique. Partage ton son du jour et découvre ceux de tes amis.

---

## ✨ Fonctionnalités

- **Son du jour** — chaque jour, partage la chanson qui tourne en boucle
- **Mécanique BeReal** — tu dois partager le tien pour voir les sons verrouillés de tes amis
- **Recherche Spotify** — trouve n'importe quelle chanson en quelques secondes
- **Moods** — Matin, Soir, Hype, Sport, Mélancolie, Focus, Party
- **Réactions & commentaires** — ❤️ 🔥 😭 🤯 💯
- **Streak** — garde ta série de jours consécutifs
- **Stats** — tes moods, tes artistes préférés du mois, tes réactions reçues
- **Explore** — le classement global des sons les plus partagés

---

## 🚀 Lancer l'app

### Prérequis
- Node.js 18+
- Expo CLI : `npm install -g expo-cli`
- Application **Expo Go** sur ton téléphone (iOS ou Android)

### Installation

```bash
cd besound
npm install
```

### Configurer Spotify (optionnel pour tester)

Sans clé Spotify, l'app fonctionne avec des données simulées.

Pour activer la vraie recherche Spotify :

1. Va sur [developer.spotify.com/dashboard](https://developer.spotify.com/dashboard)
2. Crée une nouvelle app
3. Copie `.env.example` → `.env`
4. Remplis `EXPO_PUBLIC_SPOTIFY_CLIENT_ID` et `EXPO_PUBLIC_SPOTIFY_CLIENT_SECRET`

> ⚠️ En production, ne mets jamais le `CLIENT_SECRET` dans l'app.
> Utilise une **Supabase Edge Function** pour générer le token côté serveur.

### Démarrer

```bash
npm start
```

Scanne le QR code avec Expo Go sur ton téléphone.

---

## 📁 Structure du projet

```
besound/
├── app/
│   ├── _layout.tsx              # Root layout (Stack navigator)
│   ├── share.tsx                # Modal de partage
│   ├── (tabs)/
│   │   ├── _layout.tsx          # Bottom tab navigator
│   │   ├── index.tsx            # Feed principal
│   │   ├── explore.tsx          # Classement global
│   │   ├── share-tab.tsx        # Bouton central (redirect)
│   │   ├── stats.tsx            # Mes statistiques
│   │   └── profile.tsx          # Mon profil
│   ├── screens/
│   │   ├── FeedScreen.tsx       # Logique du feed
│   │   ├── ShareScreen.tsx      # Sélection chanson + partage
│   │   └── ProfileScreen.tsx    # Profil utilisateur
│   ├── components/
│   │   ├── SongCard.tsx         # Carte de post dans le feed
│   │   └── GradientButton.tsx   # Bouton dégradé réutilisable
│   ├── store/
│   │   └── useAppStore.ts       # État global (Zustand)
│   ├── services/
│   │   └── spotify.ts           # API Spotify + fallback simulé
│   ├── hooks/
│   │   └── useCountdown.ts      # Compte à rebours temps réel
│   ├── types/
│   │   └── index.ts             # TypeScript types
│   └── constants/
│       └── theme.ts             # Couleurs, espacements, radius
├── app.json                     # Config Expo
├── babel.config.js
├── package.json
└── .env.example                 # Template de configuration
```

---

## 🛣️ Prochaines étapes (backend)

Pour passer d'un MVP local à une vraie app multijoueur :

| Fonctionnalité | Solution recommandée |
|---|---|
| Auth (email/Apple/Google) | Supabase Auth |
| Base de données posts | Supabase PostgreSQL |
| Temps réel (feed live) | Supabase Realtime |
| Recherche Spotify sécurisée | Supabase Edge Function |
| Notifications push (rappel quotidien) | Expo Notifications + Supabase cron |
| Stockage avatars | Supabase Storage |

### Schéma base de données suggéré

```sql
-- Utilisateurs
create table profiles (
  id uuid references auth.users primary key,
  username text unique not null,
  display_name text,
  avatar_emoji text default '🎧',
  created_at timestamptz default now()
);

-- Posts du jour
create table daily_posts (
  id uuid primary key default gen_random_uuid(),
  user_id uuid references profiles(id) on delete cascade,
  song_spotify_id text not null,
  song_title text not null,
  song_artist text not null,
  song_album text,
  song_art_url text,
  mood text not null,
  caption text,
  posted_at timestamptz default now(),
  unique(user_id, posted_at::date)  -- 1 post par jour max
);

-- Réactions
create table reactions (
  id uuid primary key default gen_random_uuid(),
  post_id uuid references daily_posts(id) on delete cascade,
  user_id uuid references profiles(id) on delete cascade,
  emoji text not null,
  created_at timestamptz default now(),
  unique(post_id, user_id, emoji)
);

-- Amis
create table friendships (
  id uuid primary key default gen_random_uuid(),
  user_id uuid references profiles(id) on delete cascade,
  friend_id uuid references profiles(id) on delete cascade,
  created_at timestamptz default now(),
  unique(user_id, friend_id)
);
```

---

## 📱 Captures d'écran (à venir)

| Feed | Partager | Stats | Profil |
|------|----------|-------|--------|
| 🏠 | 🎵 | 📊 | 👤 |

---

Fait avec ❤️ et beaucoup de musique 🎧
