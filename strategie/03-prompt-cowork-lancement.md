# Prompt Cowork — finalisation et lancement de la boutique

> À coller dans une session Cowork (ou à suivre manuellement). Regroupe tout ce qui reste à faire
> après le travail déjà effectué par Claude Code sur ce dépôt : actions qui demandent de l'argent
> réel, un compte tiers, un accès local (CLI), ou une décision de marque — donc hors de portée
> d'une session Claude Code web sandboxée.

## Contexte

Boutique Shopify `1w1ev1-tw.myshopify.com`, repivotée d'un ancien projet abandonné (Zeroframe,
streetwear anime) vers une boutique lifestyle sur 3 collections : **Fitness**, **Développement
Personnel**, **Tarot & Astrologie**. Audience principale : TikTok (14K abonnés, mix organique +
pubs courtes). Fournisseur retenu : **CJ Dropshipping**. Toute la stratégie et les règles de marge
sont documentées dans `strategie/01-marche-et-marge.md` de ce dépôt (`drop`) ; le brief de thème
Shopify (Dawn/Liquid) est dans `strategie/02-prompt-theme-shopify.md`.

## Déjà fait (ne pas refaire)

- 3 collections + 12 produits en brouillon créés côté Shopify.
- `CLAUDE.md`, `strategie/01-marche-et-marge.md`, `strategie/02-prompt-theme-shopify.md` réécrits
  pour la nouvelle activité (PR ouverte sur le dépôt `drop`).
- Les 2 derniers produits Zeroframe encore en brouillon ont été archivés (plus aucun produit
  Zeroframe ne peut être publié par erreur).
- Un logo provisoire (`brand/logo.svg`, wordmark "AURA" en vert sauge) a été ajouté à titre de
  point de départ visuel — pas une décision de marque finale.

## À faire — dans l'ordre

### 1. Confirmer le nom de marque
Le nom Shopify actuel ("Ma boutique") et le logo provisoire (`brand/logo.svg`, "AURA") ne sont que
des placeholders. Choisis un nom définitif (vérifier disponibilité domaine + réseaux sociaux),
renomme la boutique dans Shopify → Paramètres → Détails de la boutique, et remplace le logo.

### 2. Upgrader le plan Shopify
Le plan **trial** actuel ne permet pas d'encaisser de vente réelle. Passer à un plan payant depuis
Shopify → Paramètres → Facturation.

### 3. Installer et configurer CJ Dropshipping
- Installer l'app CJ Dropshipping depuis le Shopify App Store.
- Connecter un fournisseur pour chacun des 12 produits en brouillon.
- Configurer la **règle de pricing automatique** avant tout nouvel import :
  `prix_vente = arrondi_.99( (coût_produit + frais_port) × 2,5 )`, plancher ×2,2
  (détail complet dans `strategie/01-marche-et-marge.md` §2).
- Une fois les fournisseurs connectés, **revalider les 12 prix actuels** (19,90 € à 79,90 €,
  fixés provisoirement) contre le vrai coût CJ.

### 4. Développer le thème Shopify
En local (terminal, pas dans Cowork/le navigateur) :
```
shopify theme dev --store=1w1ev1-tw.myshopify.com
```
Ouvrir le dossier généré avec Claude Code, coller le prompt complet de
`strategie/02-prompt-theme-shopify.md`, vérifier le rendu mobile avant de publier.

### 5. Nettoyer la boutique (collections héritées)

⚠️ Claude Code (session web) a tenté de le faire automatiquement via l'API Admin Shopify
(mutation `collectionDelete`), mais l'action a été **bloquée par une garde-fou de sécurité**
(suppression = action destructive nécessitant une confirmation explicite hors session web). Deux
options :

**Option A — depuis Shopify admin (Produits → Collections), supprimer à la main :**
- `Nouveautés` (`nouveautes`) — vide
- `Hoodies & Sweats` (`hoodies-sweats`) — vide
- `Vestes` (`vestes`) — vide
- `Accessoires` (`accessoires`) — vide
- `T-Shirts` (`t-shirts`) — contient 4 produits Zeroframe déjà archivés

**Option B — si Cowork a accès à l'API Admin Shopify et peut demander confirmation à l'utilisateur**,
exécuter cette mutation GraphQL (Admin API) après validation explicite :
```graphql
mutation DeleteLegacyCollections($id1: ID!, $id2: ID!, $id3: ID!, $id4: ID!, $id5: ID!) {
  nouveautes: collectionDelete(input: {id: $id1}) { deletedCollectionId userErrors { field message } }
  hoodiesSweats: collectionDelete(input: {id: $id2}) { deletedCollectionId userErrors { field message } }
  vestes: collectionDelete(input: {id: $id3}) { deletedCollectionId userErrors { field message } }
  accessoires: collectionDelete(input: {id: $id4}) { deletedCollectionId userErrors { field message } }
  tshirts: collectionDelete(input: {id: $id5}) { deletedCollectionId userErrors { field message } }
}
```
Variables :
```json
{
  "id1": "gid://shopify/Collection/651009163600",
  "id2": "gid://shopify/Collection/651009196368",
  "id3": "gid://shopify/Collection/651009261904",
  "id4": "gid://shopify/Collection/651009294672",
  "id5": "gid://shopify/Collection/651009229136"
}
```

### 6. Publier les pages légales obligatoires (France/UE)

Shopify a des emplacements dédiés pour ça (Paramètres → Politiques), plus adaptés que des pages
génériques. Textes de départ ci-dessous — **complète tous les `[À COMPLÉTER]` avec la vraie
identité de l'entreprise avant publication**, ce sont des trames, pas des documents juridiques
définitifs (à faire relire par un professionnel si le volume de vente devient significatif).

**Mentions légales**
```
Éditeur du site : [À COMPLÉTER — raison sociale, forme juridique]
Adresse : [À COMPLÉTER]
SIRET : [À COMPLÉTER]
Email de contact : [À COMPLÉTER]
Directeur de la publication : [À COMPLÉTER]
Hébergeur : Shopify International Limited, Victoria Buildings, 2nd Floor, 1-2 Haddington Road,
Dublin 4, D04 XN32, Irlande.
```

**Conditions Générales de Vente (extrait — points obligatoires liés au dropshipping)**
```
Délais de livraison : les produits sont expédiés depuis nos fournisseurs situés en Asie. Le délai
de livraison estimé est de 1 à 3 semaines à compter de la validation de la commande, hors périodes
de forte affluence (soldes, fêtes de fin d'année).

Droit de rétractation : conformément aux articles L221-18 et suivants du Code de la consommation,
vous disposez d'un délai de 14 jours à compter de la réception de votre commande pour exercer votre
droit de rétractation, sans avoir à justifier de motif.

Garantie légale de conformité : tous nos produits bénéficient de la garantie légale de conformité
(articles L217-3 et suivants du Code de la consommation) et de la garantie des vices cachés
(articles 1641 et suivants du Code civil).
```

**Politique de confidentialité (RGPD)**
```
Nous collectons les données nécessaires au traitement de votre commande (nom, adresse, email,
téléphone) ainsi que des données de navigation via des cookies et pixels publicitaires
(Meta, TikTok, Google Analytics). Ces données sont conservées pendant la durée nécessaire au
traitement de votre commande et à nos obligations légales. Conformément au RGPD, vous disposez
d'un droit d'accès, de rectification, d'effacement et d'opposition sur vos données personnelles,
exerçable à l'adresse : [À COMPLÉTER — email de contact].
```

**Politique de retour**
```
Vous disposez de 14 jours à compter de la réception pour nous retourner un produit qui ne vous
convient pas. Contactez-nous à [À COMPLÉTER] pour lancer une demande de retour. Les frais de retour
sont à la charge du client sauf produit défectueux ou non conforme.
```

Une fois complétés : Shopify → Paramètres → Politiques, coller chaque texte dans le champ
correspondant (Politique de remboursement, Politique de livraison, Politique de confidentialité,
Conditions d'utilisation, Mention légale).

### 7. Tracking TikTok + GA4
Récupérer l'ID du pixel TikTok Business et l'ID de mesure GA4, les connecter depuis
Shopify → Paramètres → Applications et canaux de vente (ou l'app officielle correspondante).
Sans ces identifiants, impossible pour Cowork/Claude de les configurer à ta place.

### 8. Paiement + test de bout en bout
Activer Shopify Payments (ou Stripe), passer une commande test, vérifier que la commande
fournisseur CJ Dropshipping se déclenche automatiquement.

### 9. Domaine custom
Acheter/connecter un nom de domaine cohérent avec le nom de marque choisi à l'étape 1.

### 10. Lancement
Priorité à l'organique TikTok (compte 14K abonnés déjà actif) avant toute pub payante.
