# REPRISE — Site web ParcoursCA

Mis à jour le 20 décembre 2026.

## À quoi ça sert
Site vitrine public de l'application ParcoursCA, bilingue FR/EN. Une page par public (immigrants, Autochtones, Canadiens, gouvernements), des pages institutionnelles et les pages légales.

## Où c'est publié
**parcoursca.ca**, hébergé sur Vercel (`vercel.json`). Que le domaine pointe bien sur ce dépôt : à confirmer dans Vercel.

## Où est le code et services
- Code : ce dépôt, branche `main`. Site statique : pages HTML, `style.css`, `main.js`. Pas de compilation.
- Services : Vercel, Supabase et Stripe (page d'abonnement `subscribe.html`), App Store, Google Fonts.

## État actuel
- En ligne. Dernier changement de contenu : 12 novembre 2026.
- Inachevé : mention « Android : bientôt disponible » ; catégorie de partenaires « Or » vide.
- Détails dans `CLAUDE.md`.

## Branches non fusionnées
`claude/claude-md-179755252725401` (ajout de `CLAUDE.md`, PR n° 1 ouverte, non fusionnée).

## Comment relancer
```bash
npx serve -l 3456 .    # puis ouvrir http://localhost:3456
```

## Comptes à vérifier
GitHub, Vercel, registraire du nom de domaine, App Store Connect.
