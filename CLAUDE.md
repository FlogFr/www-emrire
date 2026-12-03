# CLAUDE.md — site emrire.fr

Site vitrine statique d'**Ém. Rire** (Julie Le Jeune, Instagram [@em.rire_kinesioanimale](https://www.instagram.com/em.rire_kinesioanimale/)) : communication animale et kinésiologie animale, basée à Nantes, interventions dans le Grand Ouest. Site en français, **tutoiement** partout (« je t'aide… »), ton doux et bienveillant. Les textes fournis par Julie (novembre 2026) étaient au vouvoiement : ils ont été repris quasi mot pour mot, adaptés au tutoiement.

## Commandes

```bash
python3 scripts/build.py              # construit le site dans _site/
python3 scripts/build.py --serve      # construit puis sert sur http://localhost:8000
./scripts/optimize-images.sh          # régénère src/assets/img/ et les favicons depuis images/
```

Aucune dépendance Python hors bibliothèque standard. Le script d'images demande ImageMagick 7 (`magick`, avec HEIC et WebP). Après toute modification, relancer le build : il échoue si un lien interne, une image ou une variable `{{ }}` est cassé.

## Architecture

- `src/layout.html` : gabarit commun (`<head>` SEO, en-tête, menu, pied de page). Variables `{{ nom }}`.
- `src/pages/*.html` : une page = un en-tête `clé: valeur` entre `---` puis le contenu du `<main>`.
  - Clés obligatoires : `title`, `description`, `path` (`/` ou `/slug/`, avec slash final).
  - Optionnelles : `nav` (clé du menu active), `breadcrumb` (libellé du fil d'Ariane, inséré via `{{ breadcrumb }}`), `og_title`, `og_image` (nom d'un `og-*.jpg` sans extension), `og_image_alt`, `robots: noindex`.
- `scripts/build.py` : génère `_site/`. Contient la config partagée : `OWNER`, `CONTACT` (téléphone, e-mail, Instagram, code postal), `NAV` (menu), `ICONS`, et le JSON-LD de l'entreprise (`business_jsonld` : adresse, zone d'intervention, fourchette de prix).
- `src/assets/` (css, js, fonts, img) et `src/static/` (robots.txt, favicons, manifest) sont copiés tels quels.
- `_site/` : **généré, ne jamais le modifier à la main** (ignoré par git).
- `images/` : photos originales (lourdes, ignorées par git). Seules les versions optimisées de `src/assets/img/` sont versionnées.

### Balises maison (remplacées au build)

- `<x-img src="slug" alt="..." sizes="..." [class=".."] [style=".."] [eager]>` → `<img>` WebP responsive (srcset 480/960/1440, width/height, lazy-loading). `eager` uniquement pour l'image principale au-dessus de la ligne de flottaison (une par page).
- `<x-icon name="check">` → SVG en ligne (liste dans `ICONS`).
- Variables utilisables dans les pages : `{{ breadcrumb }}`, `{{ contact_phone }}`, `{{ contact_email }}`, `{{ contact_instagram }}`, `{{ instagram_url }}`, `{{ owner }}`, `{{ year }}`.

### Ajouter une page

1. Créer `src/pages/ma-page.html` avec `path: /ma-page/`.
2. Si elle va dans le menu : l'ajouter à `NAV` dans `scripts/build.py` et dans les liens du pied de page de `src/layout.html`.
3. Le sitemap est généré automatiquement (sauf `robots: noindex`).

### Ajouter une photo

1. Déposer l'original dans `images/`.
2. Ajouter une ligne `original|nom-seo-en-francais` dans `scripts/optimize-images.sh` (nom descriptif, mots-clés, tirets, sans accents).
3. Lancer le script, puis utiliser `<x-img src="nom-seo-en-francais" alt="...">`.

## Règles SEO (à respecter à chaque modification)

- Un seul `<h1>` par page, contenant le mot-clé principal ; hiérarchie h2/h3 sans saut.
- `title` unique, 60 caractères max, terminé par `| Ém. Rire`. `description` unique, ~140–160 caractères (celle de l'accueil est le texte fourni par la cliente, à garder).
- Mots-clés locaux naturels : communication animale, kinésiologie animale, kinésiologue / communicante animalière, Nantes, Loire-Atlantique, Grand Ouest.
- Tout `alt` décrit la photo en français ; décor = `aria-hidden="true"`.
- Données structurées : `ProfessionalService` + `WebSite` sur toutes les pages (build), `BreadcrumbList` automatique, `Service` (avec `offers` : prix) sur les pages de prestation, `FAQPage` **généré au build** à partir des questions visibles (`<div class="faq"><details><summary>Question</summary><div>Réponse</div></details>`) : ne jamais l'écrire à la main. Formuler chaque question de façon explicite (elle sert aussi de question dans le JSON-LD).
- Pas de script tiers, pas de cookie, pas de Google Fonts distant (polices auto-hébergées). Les mentions légales l'affirment : les mettre à jour si on ajoute un outil de mesure d'audience ou un formulaire.
- Performance : WebP uniquement, pas de framework JS, CSS unique (`src/assets/css/style.css`).

## Design

Design original, inspiré de l'esprit du kit Elementor « Kenneli » choisi par la cliente (kit payant : ne pas en copier les fichiers ni les images de démo). Formes organiques (`.frame--blob`, `.frame--arch`), vagues entre sections (`.has-wave` + `--wave-color`), boutons pilule, empreintes décoratives (`.paws`).

- Couleurs tirées du logo, en variables CSS dans `:root` : vert `--green-700` #1C563B, crème `--cream-100` #FAF0E6, or `--gold-400` #E2C76B, sauge `--sage-*`.
- Polices : Fredoka (titres) et Nunito (texte), dans `src/assets/fonts/` (licence OFL).
- Composants : `.hero`, `.page-hero`, `.section(--sage|--cream|--green|--tight)`, `.section-head`, `.eyebrow`, `.cards`/`.card`, `.feature`, `.split`, `.checklist`, `.steps`, `.gallery` (`.wide`/`.tall`), `.cta-band`, `.faq`, `.pricing`/`.price-card`, `.contact-card`, `.notice`, `.testimonials` (`--wall` : colonnes façon masonry) / `.testimonial` (`--featured` : avis seul mis en avant). Réutiliser ces classes plutôt que d'en créer de nouvelles.

## Contenu

- Toujours garder l'avertissement : la communication et la kinésiologie animales **ne remplacent pas un vétérinaire**. Aucune promesse de guérison ni vocabulaire médical (diagnostic, traitement, soigner).
- Les infos manquantes sont marquées `<span class="tbd">…</span>` (surlignées en jaune sur le site). Les lister : `grep -rn 'class="tbd"' src/` et `CONTACT` vide dans `scripts/build.py`.

### Infos fournies par la cliente (novembre 2026)

- Contact : Julie Le Jeune, 44000 Nantes, em.rire.kinesiologie@gmail.com, 06 85 44 88 01.
- Mentions légales (décembre 2026) : micro-entreprise, nom commercial Ém. Rire, siège 2 rue Bonnamen, 44000 Nantes, SIRET 932 326 838 00012. L'adresse complète n'apparaît que dans les mentions légales (pas dans le JSON-LD : activité à domicile chez les clients).
- Zone : basée à Nantes, déplacements principalement en 44, 85, 49 ; tournées régulières dans le Finistère (29).
- Kinésiologie : 65 € la séance + frais de déplacement au-delà de 30 km autour de Nantes ; 1h30 en moyenne (prévoir 1h30 à 2h) ; à domicile ; animaux domestiques ou sauvages, y compris non manipulables et agressifs.
- Communication : de 30 à 50 € selon la durée et le nombre de questions/messages ; à distance (à partir d'une photo récente) ou en présentiel à domicile ; compte-rendu sous forme d'enregistrement vocal.
- Formation d'un an (communication + kinésiologie animale) à l'aube de ses 30 ans, spécialisation animaux sauvages.

### Avis clients (liste validée par la cliente, décembre 2026)

- 8 avis, tous 5/5, datés, tous sur `/avis/` du plus récent au plus ancien : Anne (nov. 2026), Mélodie (juin 2026), Martine (mai 2026), Niss (avr. 2026), Valentine (févr. 2026), Célia (janv. 2026), Laetitia (janv. 2026), Margot (nov. 2025). Extraits : accueil (Anne, Martine, Margot), communication animale (Mélodie), kinésiologie animale (Valentine). Les avis de Kévin et Clara (première liste de novembre) ont été retirés : absents de la liste validée.
- Les reproduire fidèlement, au vouvoiement de leurs auteurs : ne corriger que les fautes de frappe. Prénom seul. Marquage : `<figure class="testimonial">` avec `.testimonial__rating` (texte `sr-only` « Note : 5 sur 5 »), `<blockquote>` et `<figcaption>` : `<span class="testimonial__avatar" aria-hidden="true">A</span><span>Anne <time class="testimonial__date" datetime="2026-11">novembre 2026</time></span>`. Un nouvel avis se place en tête de `/avis/` (ordre chronologique inverse, annoncé dans la note « À propos de ces avis »). Mettre à jour le compteur « 8 avis » de `/avis/` en cas d'ajout.
- **Pas de JSON-LD `Review` / `AggregateRating`** : Google ignore les avis qu'une entreprise publie sur elle-même (pas d'étoiles dans les résultats). Les étoiles viendront des avis de la fiche Google Business Profile.
- Code de la consommation (avis en ligne) : garder la note « À propos de ces avis » près des avis et la rubrique « Avis clients » des mentions légales (contrôle, contrepartie, retrait sur demande).

### À compléter ou faire valider par la cliente

- Nom de l'école de formation (facultatif). La cliente a fait retirer la question « Pourquoi Ém. Rire ? » et le bloc « Règlement & annulation » (à défaut : « me consulter »).
- Barème des frais de déplacement au-delà de 30 km.
- Médiateur de la consommation (obligatoire pour une pro qui vend à des particuliers) : nom et site à ajouter aux mentions légales quand la cliente aura adhéré.

## Déploiement

**Publication automatique autorisée** : une fois une modification terminée et le build réussi (`python3 scripts/build.py`), commiter et pousser directement sur `main` (`git push origin HEAD:main`), sans passer par une pull request ni redemander l'accord. Le push publie le site : vérifier ensuite que le workflow « Déploiement GitHub Pages » est passé (`gh api repos/FlogFr/www-emrire/actions/runs?branch=main&per_page=1`). Ne jamais pousser un build qui échoue.

GitHub Actions (`.github/workflows/deploy.yml`) construit `_site/` et le publie sur GitHub Pages à chaque push sur `main`. Côté GitHub : Settings → Pages → Source « GitHub Actions », puis domaine personnalisé `emrire.fr` (pas de fichier CNAME : avec un déploiement par Actions, le domaine se règle dans les Settings).

Zone DNS gérée chez **OVH** (ns106/dns106.ovh.net). Cible : `@` en A 185.199.108.153 / .109.153 / .110.153 / .111.153 et AAAA 2606:50c0:8000::153 à 8003::153, `www` en CNAME `flogfr.github.io.` (point final obligatoire chez OVH), TXT `_github-pages-challenge-FlogFr` pour vérifier le domaine. Garder les MX et le SPF OVH (e-mails). L'ancienne redirection OVH (A 213.186.33.5 + TXT `1|www.emrire.fr`) doit être supprimée. Après la mise en ligne : déclarer le site et `https://emrire.fr/sitemap.xml` dans Google Search Console, et créer une fiche Google Business Profile (essentiel pour le SEO local).
