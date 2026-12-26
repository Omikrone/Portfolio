# Portfolio

Le site personnel de Roman, en React, TypeScript, Vite et Tailwind CSS.

**Ce dépôt est public, et un push sur `main` met le site en ligne.** N'y écris rien de privé, et ne pousse que ce que Roman a demandé.

## Où aller

| Besoin | Fichier |
|---|---|
| Liste des projets | `src/data/projects.ts` |
| Texte et images d'un projet | `public/assets/projects/<slug>/`, avec `report.md` |
| Parcours, langues, compétences | `src/pages/About.tsx` |
| Cybersécurité : score, compétitions, solutions | `src/pages/Cybersecurity.tsx`, `src/data/events.ts`, `src/data/writeups.ts` |
| CV à télécharger | `public/assets/profile/cv.pdf`, une copie à remplacer à la main |
| Mise en ligne | `.github/workflows/deploy.yml` |

## Commandes

Il faut Node 20.19 ou plus.

```bash
npm ci
npm run dev      # site en local
npm run lint
npm run build    # vérifie aussi les types, à lancer avant tout push
```

## Pièges

- **Ajouter un projet demande deux choses :** une entrée dans `projects.ts`, et son dossier dans `public/assets/projects/` avec le même `slug`.
- **Plusieurs faits sont écrits à la main :** niveau de langue, score Root-Me, recherche de stage. Ils vieillissent, vérifie-les avec Roman.
- **N'invente ni compétence, ni chiffre, ni résultat.**
