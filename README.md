# sophro-web

Site vitrine d'un cabinet de sophrologie, avec demande de rendez-vous en ligne et espace admin.

SvelteKit · Supabase · Tailwind · Nodemailer · Vercel

## Démarrage

```sh
npm install
cp .env.example .env
npm run dev
npm test
```

## Structure

- Pages de contenu prérendues
- `/rendez-vous` et `/admin/*` en SSR
- Migrations SQL dans `supabase/migrations/`

## Déploiement

1. `supabase db push` pour appliquer les migrations sur le projet de production.
2. Créer le compte admin dans Supabase (Authentication → Users).
3. Importer le repo sur Vercel et définir les variables de `.env.example`.

Indexation Google : voir [`etapes-indexation-google.md`](./etapes-indexation-google.md).
