# Mission

Ce dépôt pilote **[Nom de marque provisoire : "Aura" — à confirmer ou remplacer]**, une boutique
en ligne lifestyle vendant dans **3 univers sous une seule marque** — fitness, développement
personnel, tarot & astrologie — exploitée en **dropshipping automatisé via CJ Dropshipping**.

Ce dépôt documentait auparavant **Zeroframe** (streetwear anime, fournisseur AliExpress/DSers).
Ce projet est abandonné : la même boutique Shopify (`1w1ev1-tw.myshopify.com`) est réutilisée pour
la présente activité, sans lien de marque avec Zeroframe. Ce n'est ni une agence qui livre des
sites à des clients (`site-web-`), ni un portefeuille de sites de contenu affilié (`affiliation-`) :
c'est une boutique e-commerce que le propriétaire possède et exploite lui-même, avec vente directe
de produits physiques.

Catalogue déjà en place côté Shopify (créé avant le passage de Claude Code, ne pas recréer) :
- 3 collections publiées : **Fitness** (`fitness` — priorité business, marge la plus élevée),
  **Développement Personnel** (`developpement-personnel`), **Tarot & Astrologie**
  (`tarot-astrologie`).
- 12 produits en brouillon (4 par collection), chacun avec titre, description, prix et une image
  temporaire (à remplacer par les vraies photos une fois le(s) fournisseur(s) CJ Dropshipping
  choisis par produit).

Canal d'acquisition principal : **TikTok** (compte 14K abonnés, mix organique + pubs courtes),
audience mobile-first. Le site doit convertir vite sur mobile (chargement perçu < 3 s).

## Modèle économique — la règle non négociable

**Un client achète sur la boutique → la commande est automatiquement transmise et payée au
fournisseur CJ Dropshipping → la marge encaissée au moment de la vente couvre toujours, au
minimum, le coût produit + le transport fournisseur + les frais de paiement/plateforme.**

La boutique ne doit jamais vendre à perte. Concrètement (règle héritée du modèle Zeroframe,
**à revalider avec les coûts réels CJ Dropshipping** dès que les fournisseurs définitifs sont
choisis pour chacun des 12 produits) :

- **Prix de vente = (coût fournisseur + frais de port fournisseur) × multiplicateur de marge,
  arrondi en `.99`.** Multiplicateur minimum : **×2,5** sur le coût total fournisseur (produit +
  shipping). En dessous de ×2,2 un produit ne doit pas être publié.
- Le multiplicateur doit aussi couvrir : frais de transaction Shopify Payments/Stripe (~2,9 % +
  0,30 €), abonnement CJ Dropshipping si applicable, et une marge nette cible d'au moins 25 % du
  prix de vente après tous les frais.
- Cette règle de prix doit être appliquée **au niveau de l'outil d'automatisation (règle de
  pricing automatique de l'app CJ Dropshipping)**, pas gérée à la main : configure-la avant tout
  import produit — voir `strategie/01-marche-et-marge.md`. Ne jamais désactiver cette règle ni
  publier un produit sans qu'elle soit passée dessus.
- Les 12 produits actuellement en brouillon ont été créés avec des prix provisoires, avant
  connexion définitive d'un fournisseur CJ Dropshipping par produit. **Ne pas les publier tels
  quels** : revalider chaque prix contre le vrai coût CJ une fois le fournisseur choisi.
- Toujours resynchroniser les prix/stock fournisseur automatiquement (CJ Dropshipping le permet)
  pour ne jamais vendre un produit dont le prix fournisseur a augmenté au-delà de la marge prévue,
  ou qui est rupture de stock côté fournisseur.

## Stack

**Shopify** (boutique + paiements + thème) + **CJ Dropshipping** (app fournisseur — import
produit, règle de marge automatique, transmission et paiement automatique de la commande
fournisseur à chaque vente, synchronisation prix/stock/tracking) + domaine custom + **thème
Shopify sur-mesure** (base **Dawn**, Liquid + CSS + JS vanilla, développé en local via le Shopify
CLI — `shopify theme dev`).

Contrairement à l'ancien modèle Zeroframe (pas de dev thème custom prévu), cette activité a un
vrai chantier de thème : voir le brief complet dans `strategie/02-prompt-theme-shopify.md`, prêt à
coller dans une session Claude Code locale ouverte sur le dossier généré par `shopify theme dev`.
Ce dépôt distant (Claude Code on the web) sert de documentation, stratégie et configuration — le
développement du thème lui-même se fait en local (accès direct au thème live via le CLI Shopify,
hors de portée d'une session web sandboxée).

## Structure du dépôt

```
drop/
├── CLAUDE.md                          # ce fichier
├── strategie/
│   ├── 01-marche-et-marge.md          # marché, marge CJ Dropshipping, légal, collections, roadmap
│   └── 02-prompt-theme-shopify.md     # brief thème Shopify (Dawn/Liquid) à donner à Claude Code en local
└── brand/
    └── logo.svg                      # ancien logo Zeroframe (masque oni) — À REMPLACER, ne correspond
                                        # plus à la marque actuelle
```

## Règles

- Un produit n'est publié que s'il respecte la règle de marge ci-dessus, vérifiée par la règle de
  tarification CJ Dropshipping — jamais de prix fixé à la main sans vérifier le coût fournisseur
  réel (produit + port) au moment de l'ajout.
- **Une seule identité visuelle pour les 3 univers** (fitness / développement personnel / tarot &
  astrologie) : jamais 3 designs séparés. Voir `strategie/02-prompt-theme-shopify.md` pour la
  palette et le ton retenus.
- Toujours afficher un **délai de livraison réaliste** (fournisseur en Asie = généralement
  1 à 3 semaines) sur les fiches produit et en checkout : c'est une obligation d'information
  précontractuelle en France/UE, pas une option.
- Mentions légales, CGV, politique de confidentialité (RGPD) et droit de rétractation (14 jours,
  Code de la consommation) sont obligatoires avant la première vente — voir
  `strategie/01-marche-et-marge.md`.
- Ne jamais connecter de fournisseur en dehors de CJ Dropshipping/l'app de dropshipping choisie
  sans repasser par la règle de marge automatique.
- La boutique contient encore des collections et produits hérités de la configuration Dawn par
  défaut et de l'ancien projet Zeroframe (`nouveautes`, `hoodies-sweats`, `vestes`, `accessoires`,
  `t-shirts`, produits taggés `zeroframe`). Ils doivent être nettoyés (archivés ou supprimés côté
  admin Shopify) avant lancement public — voir `strategie/01-marche-et-marge.md` §4.
- Le nom de marque et le logo sont encore provisoires ("Ma boutique" côté Shopify, logo Zeroframe
  dans `brand/`) : à finaliser avant tout investissement pub ou lancement TikTok payant.
