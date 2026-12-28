# lp-mica.ai - Landing Mica (reproduction maquette)

Reproduction pixel-pres de la maquette `HaUZZdhbIAILkAe.jpg` (colonne gauche + colonne droite = une seule page longue) en Astro statique.

## Etat actuel (28-12-2026)

- Page complete codee et verifiee visuellement dans le navigateur integre (desktop 912 px de viewport de test + iframe 390 px) : header, hero avec prompt glassmorphism sur photo de tulipes, Capabilities (3 cartes), How It Works (etapes + onglets + image), Community (6 cartes prompts), Pricing (Free $0 / Plus $20, bandeau tulipes sur Plus), FAQ accordéon, CTA sur banniere tulipes, footer.
- Build Astro OK (`npm run build`), aucune erreur console.
- Interactions fonctionnelles : accordéon FAQ (1 panneau ouvert a la fois, le 1er ouvert par defaut comme la maquette), onglets How It Works (etat actif), chips du hero qui remplissent le champ prompt, formulaire prompt en mode demo (preventDefault).
- Bilingue FR/EN : selecteur FR/EN dans le header + bouton de langue dans le footer (a droite, libelle dynamique Francais/English). Le choix est persiste en localStorage (`mica-lang`), defaut = langue du navigateur. HTML servi en EN, dictionnaire FR dans le script inline de `index.astro`, elements marques `data-i18n` / `data-i18n-attr` (placeholder, aria-label, alt, titre de page inclus).
- Footer : tag "Conçu par Stéphane Favide" lie a https://rylao.com/ (toujours en francais, signature), a cote du copyright et des credits photos.
- Renommage : depot GitHub StephaneFavidearcadius/lp-mica.ai (remote local mis a jour), dossier local `Code_Projet\lp-mica.ai`, nom de package npm `lp-mica.ai`.

## Commandes

```bash
npm install
npm run dev      # developpement (Astro, port 4321)
npm run build    # build statique dans dist/
npm run preview  # apercu du build (port 4321)
```

## Architecture

- `src/pages/index.astro` : page unique (frontmatter : donnees prompts/pricing/FAQ en tableaux, icones SVG en chaines rendues via `set:html`). Script inline final : dictionnaire FR + bascule de langue (snapshot des textes EN d'origine au chargement, restauration au retour EN).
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

### 28-12-2026 - Bilingue FR/EN, tag footer et renommage lp-mica.ai

- Objectif : choix de langue FR/EN, tag "Conçu par Stéphane Favide" vers rylao.com dans le footer, renommer le projet sur GitHub et le dossier local en `lp-mica.ai`.
- Realise : i18n complete (header + footer switchers, `html lang` et titre de page dynamiques, persistance localStorage), tag footer lie, header responsive corrige pour les libelles FR longs (nav centrale masquee a 980 px et moins, boutons sans retour a la ligne). Depot GitHub renomme via API GitHub (credential Git Credential Manager, aucun token affiche) : StephaneFavidearcadius/lp-mica.ai, remote local mis a jour. Dossier local copie de `lp-Astro` vers `lp-mica.ai` (robocopy, historique Git et modifications inclus), session deplacee dans le nouveau dossier, `npm install` + build verifies sur place.
- Fichiers : `src/pages/index.astro` (data-i18n + dictionnaire FR + selecteurs), `src/styles/global.css` (lang-switch, footer-tag, footer-lang, breakpoints header), `package.json` et `package-lock.json` (nom lp-mica.ai), `README.md`.
- Validations : bascule FR puis retour EN restaures a l'identique (textes, placeholder, titre, aria-pressed), persistance apres reload, bouton footer FR/EN teste, lien tag verifie (href https://rylao.com/), captures FR hero + footer, console sans erreur, `npm run build` OK dans le nouveau dossier.
- Prochaine etape : supprimer l'ancien dossier `Code_Projet\lp-Astro` des que VS Code et les terminaux ouverts dessus sont fermes (voir vigilance), puis relancer `npm run dev` depuis `lp-mica.ai`.
- Points de vigilance :
  - Le renommage direct du dossier `lp-Astro` etait bloque par des handles ouverts (VS Code, shells et bridges MCP du harness OpenCode avec cwd sur l'ancien dossier, serveur `astro dev` de l'utilisateur arretes pour liberer le verrou) : copie puis bascule de session utilisees a la place. L'ancien dossier peut encore contenir des fichiers ou des buffers non enregistres VS Code : ne le supprimer qu'apres verification.
  - Le serveur `astro dev` qui tournait depuis `lp-Astro` a ete arrete pendant l'operation : relancer depuis `lp-mica.ai`.
  - La cle de traduction du lien "Pricing" du footer partage celle de la nav (`nav.pricing` = Tarifs dans les deux cas).

### 28-12-2026 - Tag footer deplace a l'extreme droite

- Objectif : tag "Conçu par Stéphane Favide" a l'extreme droite du footer bottom (ancienne place de la langue), langue deplacee sans suppression, reste du footer inchange.
- Realise : ordre du footer-bottom = copyright, credits photos, bouton de langue, tag en dernier (donc colle au bord droit grace a space-between). Aucun autre element ni regle CSS modifie.
- Fichiers : `src/pages/index.astro` (ordre des elements du footer-bottom uniquement).
- Validations : `npm run build` OK ; iframe 1200 px : tous les elements sur une ligne, bord droit du tag = bord droit de la rangee ; iframe 390 px : tag aligne a droite, langue sur la meme ligne juste avant le tag, aucun debordement horizontal ; capture mobile : rangee repliee proprement sur deux lignes, tag en bas a droite.

### 28-12-2026 - Corrections FR : espacement header et titre mobile

- Objectif : en FR, l'espacement entre le lien FAQ et le selecteur FR/EN etait quasi nul en desktop ; sur mobile, le titre hero affichait un "?" orphelin sur sa propre ligne.
- Realise : `column-gap` de 32 px sur la grille du header (20 px a 1280 px et moins) pour garantir un ecart minimal logo/nav et nav/actions ; `text-wrap: balance` sur le H1 hero et les titres de section ; espace insecable avant les "?" dans les textes FR (remplacement applique dans `setLang`) ; H1 mobile reduit a 36 px.
- Fichiers : `src/styles/global.css`, `src/pages/index.astro` (script i18n uniquement).
- Validations : `npm run build` OK ; iframe 1440 px en FR : ecart FAQ vers selecteur = 32 px, logo vers nav = 32 px ; iframe 390 px en FR : titre hero sur deux lignes equilibrees (dernier segment 205 px, plus de "?" orphelin), chips du hero 45 px au-dessus du bas de la banniere (aucun clipping), aucun debordement horizontal ; header mobile mesure a 360 px : bouton Essayer dans le conteneur, aucun debordement ; console sans erreur.

### 28-12-2026 - Mise a jour Astro 5.18.2 vers 7.5.3

- Objectif : passer le projet sur la derniere version stable d'Astro.
- Realise : `npm install astro@latest` (package.json en ^7.5.3, package-lock regenere ; Node >=22.23.4 requis par Astro 7, environnement en Node 24). Dependances auditees : 189 packages, plus que 5 vulnerabilites (3 moderate, 2 high) contre 9 avant.
- Fichiers : `package.json`, `package-lock.json`, `README.md` (aucun changement de code source necessaire).
- Validations : `npm run build` OK sous Astro 7.5.3 ; apercu relance (HTTP 200) ; page rechargee dans le navigateur integre : FR persiste, tag footer present vers rylao.com, aucune erreur console.

### 28-12-2026 - Correction du deploiement Cloudflare Workers Builds

- Objectif : corriger l'echec du pipeline Workers Builds (`Missing entry-point to Worker script or to assets directory` au `wrangler deploy`).
- Cause : le depot n'avait aucun `wrangler.jsonc` ; en CI, l'auto-configuration Wrangler ajoutait l'adapter `@astrojs/cloudflare` dans l'environnement ephemere et echouait ensuite faute de config commitee pointant sur les assets.
- Realise : site 100 % prerendu, donc configuration manuelle "Assets statiques" du guide Astro officiel : `wrangler.jsonc` cree (name `lp-mica-ai`, repris du nom detecte par le dashboard, compatibility_date 2026-12-28, assets.directory `./dist`, aucun `main` car aucun code Worker), `wrangler@4.177.0` ajoute en devDependency (version epinglee, utilisee aussi par le `npx wrangler deploy` du dashboard), `.wrangler/` ajoute au `.gitignore`. Pas d'adapter `@astrojs/cloudflare` : inutile pour un site statique.
- Fichiers : `wrangler.jsonc`, `package.json`, `package-lock.json`, `.gitignore`, `README.md`.
- Validations : `npm run build` OK ; `npx wrangler deploy --dry-run` OK (9 fichiers lus depuis dist, packaging valide, plus d'erreur d'entry-point). Aucun deploiement reel effectue en local : le deploiement se fera au prochain build du dashboard apres commit et push.
- Prochaine etape : commiter et pousser, puis relancer le build dans Workers Builds (settings inchanges : build `npm run build`, deploy `npx wrangler deploy`).
- Points de vigilance :
  - Avec `wrangler.jsonc` present, `wrangler deploy` utilise cette config statique directement et ne doit plus lancer l'auto-setup SSR (`astro add cloudflare`) qui avait pollue le build precedent.
  - Une migration vers `cf migrate` est possible plus tard, uniquement avec approbation explicite (le pipeline actuel reste sur Wrangler).

### 28-12-2026 - Deploiement Cloudflare reel du worker lp-mica-ai

- Objectif : deployer le site maintenant que l'acces Cloudflare est disponible (`cf auth login` effectue plus tot, puis `wrangler login` OAuth effectue pour ce deploiement).
- Realise : build Astro frais, `wrangler deploy` du worker `lp-mica-ai` en assets statiques (9 fichiers dans dist, 6 nouveaux ou modifies televerses dans cette version).
- URL publique : https://lp-mica-ai.favidestephanearcadius.workers.dev (Version ID 8ab24b55-0d06-4b03-9ce2-a3713455ca8a).
- Validations : reponse HTTP 200 sur l'URL publique (47 Ko) ; contenu servi contenant le tag footer et le lien rylao.com ; site ouvert dans le navigateur integre pour verification visuelle par l'utilisateur.
- Points de vigilance :
  - Wrangler a active par defaut `workers_dev` et les Preview URLs (publiques) : ajouter `"preview_urls": false` dans wrangler.jsonc si des URLs de preview publiques ne sont pas souhaitees.
  - Le deploiement local ne remplace pas le commit/push : commiter `wrangler.jsonc`, package.json/lock et .gitignore pour que Workers Builds (branche GitHub) redeploie la meme configuration au prochain push.
