# Prompt Claude Code — thème Shopify (site unique, 3 collections)

> Version révisée du brief original. Les ajouts/changements par rapport à la version fournie sont
> marqués 🆕. Le reste est conservé tel quel — le brief original était déjà solide.

## État actuel (déjà fait, ne pas refaire)

- Boutique Shopify existante : `1w1ev1-tw.myshopify.com` (plan **trial** — 🆕 upgrader le plan
  avant de pouvoir encaisser une vente réelle, voir `01-marche-et-marge.md` §5).
- 3 collections créées et publiées : **Fitness** (handle `fitness`), **Développement Personnel**
  (handle `developpement-personnel`), **Tarot & Astrologie** (handle `tarot-astrologie`).
- 12 produits créés en brouillon (4 par collection), chacun avec titre, description, prix et une
  image temporaire (à remplacer plus tard par les vraies photos du fournisseur CJ Dropshipping
  choisi). La collection Fitness est la priorité business (marge la plus élevée — 🆕 provisoire,
  à revalider une fois les coûts CJ Dropshipping réels connus, voir `01-marche-et-marge.md` §2).
- 🆕 La boutique contient aussi des collections héritées du thème Dawn par défaut et d'un ancien
  projet abandonné (`nouveautes`, `hoodies-sweats`, `vestes`, `accessoires`, `t-shirts`) : ne pas
  les afficher dans la navigation ni sur la page d'accueil, elles seront nettoyées côté admin.

## ⚠️ Étape manuelle avant de lancer Claude Code

1. Dans l'admin Shopify (Boutique en ligne → Thèmes), ajoute un thème de dev basé sur "Dawn".
2. Installe le Shopify CLI, lance `shopify theme dev --store=1w1ev1-tw.myshopify.com`, ouvre le
   dossier généré avec Claude Code.
3. Colle le prompt ci-dessous à la racine de ce dossier.

## Prompt à donner à Claude Code

Tu travailles sur un thème Shopify (base Dawn, Liquid + CSS + JS vanilla) pour une boutique
lifestyle qui vend dans 3 collections déjà existantes et déjà peuplées de produits :

- "fitness" (priorité business, marge la plus élevée)
- "developpement-personnel"
- "tarot-astrologie"

Cible : trafic TikTok mobile-first (compte 14K abonnés, mix organique + pubs courtes).

Objectif : conversion rapide sur mobile, chargement perçu en moins de 3 secondes.

IDENTITÉ VISUELLE : un seul design cohérent pour tout le site (PAS 3 identités séparées), qui doit
rester crédible sur les 3 univers à la fois.

🆕 Palette figée (au lieu de "terracotta ou vert sauge" — trancher évite les allers-retours en
cours de dev) :
- Fond principal : beige neutre `#F3EFE8`
- Texte / fond sombre : quasi-noir `#161513`
- Blanc cassé (cartes, surfaces) : `#FDFCFA`
- **Accent retenu : vert sauge `#7C8A6E`** (plus cohérent avec les 3 univers à la fois — se lit
  "nature/mieux-être" pour dev perso et tarot sans tomber dans le violet ésotérique, et reste
  crédible en sport sans virer agressif). Le terracotta (`#C1694F`) peut servir de second accent
  ponctuel (badges "tendance", urgence) pour éviter la monotonie — mais sauge reste la couleur
  dominante de marque.
- Éviter tout violet/lavande et tout orange fluo.

Typographie : une sans-serif moderne pour les titres, lisible en petit sur mobile (ex. empilement
`Inter`/system-ui en fallback — 🆕 le thème doit fonctionner même si aucune police custom n'est
achetée/chargée).

Travail à faire :

### 1. Page d'accueil
- Hero mobile plein écran avec accroche générale liée au mieux-être (couvre les 3 univers), CTA
  unique "Découvrir" sans scroll.
- 3 blocs "collection" cliquables (Fitness / Développement Personnel / Tarot & Astrologie), chacun
  avec une image de fond distincte mais un même gabarit visuel.
- Section bestsellers : grid des produits vedettes toutes collections confondues, badge "tendance"
  sur les produits Fitness en priorité.
- Section réassurance (livraison suivie, paiement sécurisé, retours) en icônes.
- Bandeau urgence discret (offre de lancement) non intrusif.
- 🆕 Bloc capture email (newsletter / réduction premier achat) avant le footer — canal de
  reciblage indépendant de TikTok, utile vu que le compte n'a pas encore de pub payante active.

### 2. Page collection (`collection.liquid`)
- Doit bien fonctionner pour les 3 handles existants (fitness, developpement-personnel,
  tarot-astrologie) sans code spécifique à chacune — un seul template réutilisable.
- Grid produits mobile 2 colonnes, filtres simples (prix, disponibilité).
- Bannière de tête de collection avec titre + description (déjà remplies côté admin).

### 3. Page produit
- Galerie image en haut, prévoir aussi le format vidéo carré (contenu réutilisé depuis TikTok).
- Prix, bouton "Acheter maintenant" (dynamic checkout) au-dessus du bouton panier classique.
- Réassurance sous le CTA, visible sans scroll sur mobile.
- Description en bullet points (déjà fournie dans le champ description de chaque produit).
- Cross-sell : 3 produits de la même collection en bas de page.
- 🆕 Mention du délai de livraison réaliste (1 à 3 semaines, expédition depuis l'Asie) visible sur
  la fiche produit — obligation d'information précontractuelle, pas une option (voir
  `01-marche-et-marge.md` §3).

### 4. Navigation
- Menu mobile (burger) avec les 3 collections en entrées principales + Accueil + Contact.
- 🆕 Ne pas inclure les collections héritées (`nouveautes`, `hoodies-sweats`, `vestes`,
  `accessoires`, `t-shirts`) dans le menu, même si elles existent encore côté admin.
- Barre de recherche accessible en un tap.
- Footer minimal : CGV, politique de retour, mentions légales, contact, lien TikTok.
  (🆕 mentions légales ajoutées à la liste — obligatoire avant vente en France/UE.)

### 5. Performance
- Lazy-load des images hors écran, formats WebP, pas de librairies JS lourdes non essentielles.
- 🆕 Prévoir un `<img>` placeholder neutre (silhouette produit dans la palette de marque, pas une
  icône "image cassée") pour les fiches où `featured_image` est vide — cohérent avec le point déjà
  noté dans les contraintes.

### 6. Checkout
- Ne touche pas au checkout natif, vérifie juste que le bouton dynamic checkout (Shop Pay) est
  activé dans les paramètres du thème.

### 7. 🆕 Tracking (absent du brief original, nécessaire vu que TikTok est le canal principal)
- Vérifie/active le pixel TikTok et Google Analytics 4 dans les paramètres de la boutique
  (Shopify → Paramètres → Applications et canaux de vente, ou via un thème app extension) —
  sans ce tracking, impossible de mesurer ce qui marche sur TikTok organique vs. payant.
- Ne code pas de tracking custom en dur dans le thème si une app/extension officielle existe déjà
  pour ça — préférer la config native Shopify.

### 8. 🆕 SEO de base
- Balises meta title/description par page produit/collection (déjà gérables depuis les templates
  Dawn standard — vérifier qu'elles ne sont pas écrasées).
- `alt` renseigné sur toutes les images (utiliser le titre produit à défaut d'un alt custom).

## Contraintes

- Reste sur la structure de sections JSON de Dawn pour que je puisse éditer le contenu depuis
  l'admin Shopify après coup.
- Code commenté en français, noms de variables en anglais.
- Lance `shopify theme check` et corrige toutes les erreurs avant de me dire que c'est fini.
- Les produits ont déjà des images (temporaires, à remplacer plus tard) — ne bloque pas le
  développement dessus, prévois juste que `featured_image` peut être vide sur certaines fiches.

## Après le passage de Claude Code

- Vérifie en local (`shopify theme dev`) avant de publier.
- Une fois le fournisseur CJ Dropshipping choisi pour chaque produit, remplace les images
  temporaires et revalide le prix contre la règle de marge (`01-marche-et-marge.md` §2).
- 🆕 Supprime manuellement les collections démo vides (`nouveautes`, `hoodies-sweats`, `vestes`,
  `accessoires`) et le contenu résiduel Zeroframe dans `t-shirts` — aucun outil d'intégration
  actuel ne le fait automatiquement.
- Publie le thème depuis l'admin seulement quand tu es satisfait du rendu mobile.
