# Go Cosmic — direction du design actuel (brief de passation)

Document de contexte pour une nouvelle exploration graphique de **gocosmic.dev**.
Objectif : faire évoluer le design **sans rupture** avec ce qui est déjà en production.
Source de vérité des tokens : `app/globals.css`. Détail complet : `DESIGN_GUIDELINE.md`.

---

## 1. Positionnement

Go Cosmic est un **studio indépendant de dev web & mobile**. La direction créative retenue (V1
« Cosmic Lab », validée contre une V2 brutaliste « Mission Control » archivée) est un
**immersive tech editorial** à univers **spatial / mission-control** : fond quasi-noir, champ
d'étoiles en canvas, accents orange « ignition », libellés techniques en mono.

Ton : sérieux, hyper-compétent, jamais pompeux ni gadget. Sobre et premium.

## 2. Les quatre règles qui tranchent tout

1. **Sombre par défaut** — le fond est le `void`. La lumière vient des étoiles, des glows et du texte.
   Pas de grandes surfaces claires.
2. **L'accent est rare** — un seul point d'accent fort par zone (un CTA, un titre, un point de signal).
3. **Le mono parle « technique »** — eyebrows, coordonnées, statuts, métadonnées en mono majuscule
   espacé : c'est la signature « HUD ».
4. **Discrétion > décoration** — chaque élément gagne sa place. Pas de remplissage, pas d'emoji,
   pas de fausses stats.

## 3. Palette (telle qu'implémentée)

| Token | Hex | Rôle |
|---|---|---|
| `void` | `#020617` | fond principal de tout le site |
| `ghost` | `#F8F8FF` | texte principal |
| `aerospace` | `#FF4F00` | accent primaire — CTA, signal, dégradés de titre |
| `royal` | `#7851A9` | accent secondaire — planète, glows |
| `jungle` | `#29AB87` | accent système — disponibilité / online / succès |
| `space` | `#1E2952` | bleu nuit, fond de section alternatif |
| `cosmic-latte` `chocolate` `misty-rose` `outer-space` | — | accents rares / support |

Échelles dérivées (à préférer aux gris bruts) : bordure `ghost/8`, bordure appuyée `ghost/15`,
texte secondaire `ghost/55`, méta `ghost/35`, surface de carte `ghost/[0.02]`.
Les accents s'emploient en **halos radiaux** derrière le contenu plutôt qu'en aplats.

❌ Interdits : `blue-*`, `gray-*`, `slate-*` bruts pour du texte de marque ; couleur inventée hors charte.

## 4. Typographie

- **Space Grotesk** (`--font-display`) — titres, nav, boutons, chiffres.
- **Inter** (`--font-body`) — corps de texte.
- **Mono** (Space Mono / JetBrains Mono) — eyebrows, coordonnées, statuts, tags techniques :
  `10–11px`, uppercase, `tracking` .12–.28em.

Titres : poids 500–700, tracking serré (−0.02 à −0.04em), line-height 0.95–1.05, `clamp()` responsive
(hero jusqu'à ~11vw / 180px). Italique léger 300 en `ghost/55` comme **emphase éditoriale**
dans les titres. Corps ≥ 14px.

## 5. Layout & formes

Conteneur `max-w-7xl`, padding `px-4 sm:px-6 lg:px-8`. Rythme vertical généreux (`py-16` → `py-24`,
jusqu'à 140px desktop). Pills `rounded-full` pour tout l'interactif, cartes `rounded-xl/2xl`.
Bordures toujours en opacité `ghost`. Grilles de cartes en motif « gap 1px » (séparateurs fins).
Toujours flex/grid + `gap`, jamais du flow inline.

## 6. Mouvement

Easing par défaut `cubic-bezier(.16,1,.3,1)`. Micro-interactions 200–300ms, reveals 400–900ms,
stagger **50ms** par item. Patterns signature : reveal-on-scroll (opacity + translateY 28px),
parallaxe pointeur douce, warp du starfield au hover du CTA, boutons magnétiques, glow pulsé,
dégradé animé sur le titre de CTA.

`prefers-reduced-motion` est **obligatoire** sur tout composant animé (prop `respectReducedMotion`).

## 7. Éléments signature à conserver

- **Eyebrow** : point `aerospace` + mono uppercase, format `[ NOM · NN ]` ou `SECTOR — STUDIO`.
- **Signal dot** : point `jungle` + halo pulsé = disponible / online (sémantique forte).
- **Labels HUD** : coordonnées (`48.7°N · 6.2°E`), versions (`v2.026.05`), compteurs (`[ 01 / 04 ]`),
  statuts (`SIGNAL · STABLE`) en `ghost/35`, avec parcimonie.
- **Starfield + glow** : canvas 2D maison (sans Three.js), en `-z-20`, réservé aux moments immersifs
  (hero, CTA) ; ailleurs `bg-void` plat.
- **Boutons pill** : primary `bg-aerospace text-void` + glow ; ghost `border-ghost/15`.
- **Cartes** : `bg-ghost/[0.02]`, `border-ghost/8`, numéro mono, tags en chips mono bordées.
- **Glyphes SVG géométriques** (crosshair, `◇`, `✶ ✦`, flèches) en `currentColor` — **jamais d'emoji**.

## 8. Ce qui est déjà implémenté (à ne pas casser)

Composants shippés : `Header`, `HeroSection`, `StatusBar`, `Starfield`, `CosmicCursor`, `ServicesGrid`,
`ProcessTimeline`, `Journey`, `Planet`, `PricingSimulator`, `PricingTeaser`, `AsciiMarquee`, `CTAFinal`,
`Footer`, `Loader`, `LanguageSwitcher`, `CookieConsent`.

Contraintes techniques du repo : Next.js + Tailwind v4 (tokens `@theme`), i18n `next-intl` **5 locales**
(en/fr/es/de/it), séparation rendu `.tsx` / logique `.hook.ts`, `motion/react` pour les animations riches,
WCAG AA, cibles tactiles ≥ 44px, Lighthouse ≥ 90, couverture de tests ≥ 90 %.

## 9. Marge de manœuvre pour la nouvelle version

À **garder** : palette et tokens, les trois polices, fond sombre, signature mono/HUD, starfield,
rareté de l'accent, pills et rayons.

Où l'on peut **pousser** sans rupture : composition et hiérarchie éditoriale des sections, densité et
rythme vertical, traitement des cartes et des grilles, typographie de détail (échelle, emphases),
chorégraphie des reveals, usage plus affirmé de `royal`/`space` sur certaines sections, mise en avant
du travail (projets / case studies) aujourd'hui la partie la plus faible.

À **éviter** : gradients décoratifs empilés, néons, multi-accents dans une même zone, cartes
« bordure gauche colorée », ombres lourdes, emoji, contenu de remplissage.
