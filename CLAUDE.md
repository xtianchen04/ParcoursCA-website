# CLAUDE.md — Site web ParcoursCA (parcoursca.ca)

Guide de reprise pour Claude Code et pour toute personne qui rouvre ce dépôt.

## C'est quoi
Site vitrine public de l'application mobile **ParcoursCA** (iOS, Android à venir).
Public visé : immigrants, Autochtones, Canadiens, gouvernements.
Bilingue FR/EN, l'application étant annoncée en 22 langues.
Dépôt : `xtianchen04/parcoursca-website`, branche unique `main`.

## Technologies
- Site **statique** : pages `.html`, `style.css`, `main.js`. Pas de framework ni de compilation.
- Hébergement **Vercel**. Les réécritures d'URL propres sont dans `vercel.json`.
- Icônes Lucide (via unpkg) et polices Google Fonts.

## Lancer en local
```bash
npx serve -l 3456 .     # puis ouvrir http://localhost:3456
```
La configuration équivalente est dans `.claude/launch.json`.

## Où est quoi
- `index.html` : accueil, avec les partenaires par niveau (Platine, Or à venir).
- `immigrants.html`, `autochtones.html`, `canadiens.html`, `gouvernements.html` : les parcours par public.
- `a-propos.html`, `predepart.html`, `affilies.html` : pages institutionnelles.
- `subscribe.html` : redirection vers le paiement Stripe (règle Apple 3.1.1). Elle appelle la fonction Supabase `create-checkout` et est exclue de `robots.txt`.
- Pages légales FR : `politique-confidentialite`, `conditions-utilisation`, `conformite-lprpde`, `legal`.
- Pages légales EN : `privacy`, `privacy-policy`, `terms-of-service`, `pipeda-compliance`.
- `preview-app-mockup.html` : maquette interne, exclue de `robots.txt`.
- `assets/partners/` : logos des partenaires.
- `sitemap.xml` et `robots.txt` : référencement. **Mettre à jour `lastmod` à chaque changement de contenu.**

## Conventions
- Chaque texte est en double : `data-fr="…"` et `data-en="…"` sur l'élément (voir `main.js` pour la bascule de langue, mémorisée dans le navigateur).
- Quand on modifie un texte, mettre à jour **les deux langues**.
- Le nombre de langues de l'application est « 22 » partout. Garder ce chiffre cohérent.
- Lien App Store : `https://apps.apple.com/ca/app/parcoursca/id6784901044`.

## Services externes
Vercel (hébergement), Supabase (paiement via la fonction `create-checkout`), Stripe (abonnements), Apple App Store, OneSignal (notifications, cité dans la confidentialité), Google Fonts, unpkg.
La clé Supabase présente dans `subscribe.html` est la clé publique « anon », faite pour être visible dans le navigateur. Ne jamais y mettre de clé secrète.

## Dépôts liés (même compte GitHub `xtianchen04`)
- `ParcoursCA` (privé) : l'application elle-même (React + Capacitor + Supabase), servie sur app.parcoursca.ca.
- `oics-communautaire` : site de l'organisme partenaire OICS.
- `oics-portail` : portail interne OICS.
- `nexkid` : application éducative pour enfants (partenaire Platine).
- `manheim-tax` : logiciel comptable (partenaire Manheim Tax).
- `fjordtech-finance` : site de FjordTech Finance, qui inclut ComplyHub (partenaire).

## État et à faire (au 18 déc. 2026)
Dernier commit : 12 nov. 2026, refonte « trois parcours ».
- « Android : bientôt disponible » sur `index.html` et `canadiens.html` : à changer à la sortie Android.
- Catégorie partenaires « Or » : « Bientôt disponible » (emplacements vides) dans `index.html`.
- Vérifier dans Vercel que le domaine `parcoursca.ca` pointe bien sur ce dépôt.
- Le dépôt ne contient aucun test ni étape de compilation : vérifier à l'œil dans le navigateur (FR et EN, mobile et ordinateur).

## Règles de travail
- Ne jamais écrire de clé secrète, de jeton ou de mot de passe dans le dépôt.
- Ne pas pousser sur `main` ni créer de PR sans demande explicite.

> Reprise du projet (où c'est publié, services, état, comment relancer) : voir [REPRISE.md](REPRISE.md).
