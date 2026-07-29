# Mission

Ce dépôt pilote **Zeroframe**, une boutique en ligne de vêtements et accessoires anime /
streetwear japonisant (masque oni comme identité visuelle), exploitée en **dropshipping
automatisé**. Ce n'est ni une agence qui livre des sites à des clients (`site-web-`), ni un
portefeuille de sites de contenu affilié (`affiliation-`) : c'est une boutique e-commerce que le
propriétaire du dépôt possède et exploite lui-même, avec vente directe de produits physiques.

Le propriétaire fournit les produits (liens fournisseur AliExpress/Alibaba) à lister sur la
boutique ; ce dépôt documente la stratégie, la structure, la marge et l'automatisation qui font
tourner la boutique.

## Modèle économique — la règle non négociable

**Un client achète sur Zeroframe → la commande est automatiquement transmise et payée au
fournisseur (AliExpress) → la marge encaissée par Zeroframe au moment de la vente couvre
toujours, au minimum, le coût produit + le transport fournisseur + les frais de paiement/plateforme.**

Zeroframe ne doit jamais vendre à perte. Concrètement :

- **Prix de vente = (coût fournisseur + frais de port fournisseur) × multiplicateur de marge,
  arrondi en `.99`.** Multiplicateur minimum : **×2,5** sur le coût total fournisseur (produit +
  shipping). En dessous de ×2,2 un produit ne doit pas être publié.
- Le multiplicateur doit aussi couvrir : frais de transaction Shopify Payments/Stripe (~2,9 % +
  0,30 €), abonnement DSers si applicable, et une marge nette cible d'au moins 25 % du prix de
  vente après tous les frais.
- Cette règle de prix doit être appliquée **au niveau de l'outil d'automatisation (DSers)**, pas
  gérée à la main : DSers permet de définir une règle de tarification automatique appliquée à
  chaque import produit (voir `strategie/01-marche-et-marge.md`). Ne jamais désactiver cette règle
  ni publier un produit sans qu'elle soit passée dessus.
- Toujours resynchroniser les prix/stock fournisseur automatiquement (DSers le fait) pour ne
  jamais vendre un produit dont le prix fournisseur a augmenté au-delà de la marge prévue, ou qui
  est rupture de stock côté fournisseur.

## Stack

**Shopify** (boutique + paiements + thème) + **DSers** (app officielle partenaire AliExpress —
import produit, règle de marge automatique, transmission et paiement automatique de la commande
fournisseur à chaque vente, synchronisation prix/stock/tracking) + domaine custom.

Pas de développement Next.js custom pour la boutique elle-même : une automatisation fiable et
conforme aux CGU d'AliExpress passe par l'app officielle DSers, pas par un bot maison qui
scraperait/achèterait sur AliExpress (fragile, bannissable, et risqué avec des moyens de
paiement automatisés). Ce dépôt sert de **documentation, stratégie et configuration** — pas de
codebase applicative.

Si un futur besoin (page de destination sur-mesure, landing produit hors Shopify, outil interne)
justifie du code, réutiliser une version allégée du starter Next.js de `site-web-`, dans un
sous-dossier dédié, jamais mélangé à la configuration Shopify.

## Structure du dépôt

```
drop/
├── CLAUDE.md                        # ce fichier
├── strategie/
│   └── 01-marche-et-marge.md        # marché, concurrents, règle de marge détaillée, légal, collections
└── brand/
    └── logo.svg                     # logo Zeroframe (masque oni + wordmark)
```

## Règles

- Un produit n'est publié que s'il respecte la règle de marge ci-dessus, vérifiée par la règle de
  tarification DSers — jamais de prix fixé à la main sans vérifier le coût fournisseur réel
  (produit + port) au moment de l'ajout.
- Toujours afficher un **délai de livraison réaliste** (fournisseur en Asie = généralement
  1 à 3 semaines) sur les fiches produit et en checkout : c'est une obligation d'information
  précontractuelle en France/UE, pas une option.
- Mentions légales, CGV, politique de confidentialité (RGPD) et droit de rétractation (14 jours,
  Code de la consommation) sont obligatoires avant la première vente — voir
  `strategie/01-marche-et-marge.md`.
- Ne jamais connecter de fournisseur en dehors de DSers/l'app de dropshipping choisie sans
  repasser par la règle de marge automatique.
