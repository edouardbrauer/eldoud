# AGENTS.md — EL DOUD

## Contexte
App Next.js (TS) en thème sombre. Objectif : moteur d'inspiration multimodal.
Entrées: texte/URL/PDF/DOCX/images/audio/vidéo (lien). OCR + transcription + chapitrage.
Recherche web profonde (sources généralistes + biblio + audiovisuel). Classement: similarité → fraîcheur.
Fiches: mini-cartes + fiche détaillée (résumé ≥ 1000 mots, sources citées).
Générations dérivées: synopsis (livre), dossier film, note de recherche, exec summary (startup).
Exports: PDF/DOCX/MD/JSON. Local-first (IndexedDB) pour historique/favoris/versions.

## Environnement
- Node LTS, pnpm
- Next.js 14 (app router, TS)
- API clés via `.env.local`: OPENAI_API_KEY, BING_API_KEY (ou SERPAPI), ...
- Vector store local: pgvector ou local faiss-lite (MVP)
- Tests: Vitest + Playwright (smoke)

## Tâches type
- `pnpm i` • `pnpm test` • `pnpm build`
- Implémenter pages: `/` (upload + champ), `/results` (grille), `/item/[id]` (fiche)
- Services: `search/aggregate`, `extract/ocr`, `transcribe/chapters`, `rank/embeddings`
- Exporteurs: `export/pdf`, `export/docx`, `export/md`, `export/json`
- Persistance locale: IndexedDB (Dexie) + export/import workspace `.eldoud`

## Standards
- TS strict, ESLint + Prettier
- UI accessible (WCAG AA), composants réutilisables
- Aucune reproduction intégrale de contenu sous droits ; toujours citer/relier la source.

## Tests attendus
- `pnpm test` doit passer
- e2e: chargement fichier PDF, affichage 12 mini-fiches, ouverture d'une fiche, export MD

## Commandes utiles
- Dev: `pnpm dev`
- Build: `pnpm build`
- Test: `pnpm test`
