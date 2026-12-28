# Lp_Astro - Landing Mica (reproduction maquette)

Reproduction pixel-pres de la maquette `HaUZZdhbIAILkAe.jpg` (colonne gauche + colonne droite = une seule page longue) en Astro statique.

## Etat actuel (28-12-2026)

- Page complete codee et verifiee visuellement dans le navigateur integre (desktop 912 px de viewport de test + iframe 390 px) : header, hero avec prompt glassmorphism sur photo de tulipes, Capabilities (3 cartes), How It Works (etapes + onglets + image), Community (6 cartes prompts), Pricing (Free $0 / Plus $20, bandeau tulipes sur Plus), FAQ accordéon, CTA sur banniere tulipes, footer.
- Build Astro OK (`npm run build`), aucune erreur console.
- Interactions fonctionnelles : accordéon FAQ (1 panneau ouvert a la fois, le 1er ouvert par defaut comme la maquette), onglets How It Works (etat actif), chips du hero qui remplissent le champ prompt, formulaire prompt en mode demo (preventDefault).

## Commandes

```bash
npm install
npm run dev      # developpement (Astro, port 4321)
npm run build    # build statique dans dist/
npm run preview  # apercu du build (port 4321)
```

## Architecture

- `src/pages/index.astro` : page unique (frontmatter : donnees prompts/pricing/FAQ en tableaux, icones SVG en chaines rendues via `set:html`).
- `src/styles/global.css` : design system complet (tokens : encre `#0b0b0c`, gris titres `#a6a6ab`, orange `#ff4b0a`, cartes `#f4f4f6`) + responsive 1024 / 860 / 560 px + `prefers-reduced-motion`.
- `public/images/` : `hero-tulips.jpg`, `how-tulips.jpg`, `shard-a.jpg` (meme photo que how), `capability-chat.jpg`.
- `public/favicon.svg` : eclaireur blanc sur fond noir arrondi.

## Assets et licences (important)

La generation d'images IA etait indisponible (solde OpenCode vide), donc photos libres CC BY remplacees via Openverse/Wikimedia :

- Hero, How, shards pinwheel : « Red tulip(s), blue sky » par London looks, CC BY 2.0 (Flickr/Openverse).
- Carte Chat & Write : « 1 Red Tulip » par Dennis Wong, CC BY 2.0 (Wikimedia Commons).
- Attribution affichee en petit dans le footer du site.
- Carte « Talk It Through » : fleur orange en SVG inline (aucune licence), sphere orange + ondes vocales.
- Pinwheel « Generate Images » : les photos ci-dessus en eclats CSS rotates autour d'un hub central.
- Choix ecartes pour licence NC/ND : ov3/ov4 Openverse (BY-NC / BY-NC-ND) supprimes du projet.

## Journal de reprise

### 28-12-2026 - Reproduction initiale de la maquette

- Objectif : reproduire la landing Mica au pixel pres en Astro.
- Realise : scaffold manuel Astro 5 (`package.json`, `astro.config.mjs`, `tsconfig.json`), page complete, CSS sur mesure sans framework UI, photos CC BY, fleur SVG, pinwheel CSS.
- Fichiers : `src/pages/index.astro`, `src/styles/global.css`, `public/images/*`, `public/favicon.svg`, `.gitignore`.
- Validations : `npm run build` OK ; captures navigateur par section (hero, capabilities, how, community, pricing, FAQ, CTA) comparees a la maquette ; iframe 390 px : grille 1 colonne, nav masquee, H1 39 px, aucun debordement horizontal ; clics FAQ/onglets/chips verifies par script ; console sans erreur.
- Prochaine etape : recette visuelle a 1440 px reels par l'utilisateur ; eventuellement remplacer la photo hero par l'image IA d'origine si la maquette source est fournie en fichier.
- Points de vigilance :
  - La photo hero (tulipe rouge unique sur ciel bleu) differe du rendu IA de la maquette (2 tulipes centre + texture halftone chiffres) : composition et palette proches, pas identiques. L'overlay points halftone est masque en ellipse sur la tulipe.
  - Les citations des 3 premieres cartes Community sont reconstituees (croppees dans la maquette) ; celles du bas sont transcrites de la maquette.
  - Le viewport du navigateur de test faisait 912 px : les rendus 1440 px (H1 62 px, titres 42 px) n'ont pas ete captures, seulement le code responsive est en place.
  - `npm install` a signale des scripts esbuild/sharp non approuves, mais le build passe sans touche.
