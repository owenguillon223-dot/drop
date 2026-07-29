# Zeroframe — marché, marge, légal, collections

## 1. Marché

Le vêtement/accessoire anime (streetwear japonisant, oni, katana, manga graphique) est une niche
de merchandising porté par la croissance de la consommation anime en Occident (streaming
Crunchyroll/Netflix, conventions, culture Y2K/streetwear). Signaux de marché à surveiller côté
acheteur :
- Demande forte sur les silhouettes streetwear : hoodies oversize, t-shirts graphiques,
  vestes/coachs jackets, bonnets/casquettes — plus facile à sourcer en dropshipping que des
  pièces techniques (pas de tailles complexes, marge correcte, poids/volume faible = port
  raisonnable).
- Acheteurs jeunes (16-30 ans), forte influence TikTok/Instagram/Pinterest, sensibles au visuel
  de marque autant qu'au produit — d'où l'importance d'une identité (masque oni) reconnaissable.
- Concurrence déjà installée sur le segment "anime merch" généraliste (boutiques officielles type
  Crunchyroll Store, rayons anime de Hot Topic, multiples petites boutiques Shopify dropshipping).
  L'angle de différenciation réaliste pour une nouvelle boutique n'est pas "plus large que tout le
  monde" mais un **style visuel fort et cohérent** (esthétique oni/japonaise sombre et premium
  plutôt que fan-art générique) et une **exécution UX/marque supérieure** aux boutiques
  dropshipping low-effort typiques du secteur.

À valider avant d'investir en pub : le choix de niche précis (anime générique vs. un univers/style
graphique particulier) et le pays de vente prioritaire (marge/RPM et coûts pub Meta/TikTok très
différents FR vs. US/UK — cf. `affiliation-/strategie/01-strategie-globale.md` pour la logique de
comparaison de marché déjà utilisée sur les autres actifs du propriétaire).

## 2. Règle de marge — jamais vendre à perte

**Formule appliquée à chaque produit importé (configurée comme règle automatique dans DSers) :**

```
prix_vente = arrondi_99( (cout_produit_fournisseur + frais_port_fournisseur) × 2.5 )
```

- Multiplicateur plancher : **×2,5**. En dessous de ×2,2 sur le coût total fournisseur (produit +
  port), le produit n'est pas publié.
- Exemple : t-shirt fournisseur 6,50 € + port 2,50 € = 9,00 € de coût total.
  Prix de vente = 9,00 × 2,5 = 22,50 € → arrondi **22,99 €**.
  Marge brute avant frais paiement ≈ 13,99 € (62 % du prix de vente).
- Frais à couvrir sur cette marge brute avant marge nette : Shopify Payments/Stripe (~2,9 % +
  0,30 €, soit ~0,97 € sur cet exemple), abonnement DSers si plan payant utilisé. Il reste une
  marge nette confortable même après ces frais — c'est volontairement large pour absorber les
  variations de prix fournisseur, la casse/retours, et les frais publicitaires d'acquisition
  (souvent le plus gros poste de coût réel en dropshipping, bien plus que le coût produit).
- **Resynchronisation automatique obligatoire** (fonction native DSers) : si le fournisseur
  augmente son prix ou passe en rupture, DSers doit mettre à jour ou désactiver le produit
  automatiquement — jamais de prix Shopify figé manuellement sans lien avec le coût réel.
- Ne jamais publier un produit dont le fournisseur a une note vendeur/avis insuffisants ou un
  historique de délais imprévisibles : le risque n'est pas seulement la marge, c'est le
  remboursement client + le temps de support.

## 3. Obligations légales (vente en France/UE)

Obligatoire avant la première vente réelle :
- **Mentions légales** (identité de l'exploitant, hébergeur, contact).
- **CGV** précisant explicitement : délais de livraison réalistes (produits expédiés depuis l'Asie
  via le fournisseur — annoncer 1 à 3 semaines, pas les délais Shopify par défaut), modalités de
  retour, garantie légale de conformité.
- **Droit de rétractation** de 14 jours (Code de la consommation) — le dropshipping ne dispense
  pas de cette obligation.
- **Politique de confidentialité RGPD** (données clients, cookies, pixels pub Meta/TikTok/Google).
- **TVA** : si vente à des particuliers dans l'UE au-delà du seuil de 10 000 €/an de ventes
  intracommunautaires à distance, régime **OSS (One Stop Shop)** à mettre en place plutôt que de
  facturer la TVA française à tous les pays UE.
- Mentionner clairement l'origine/le mode d'expédition si le produit est envoyé directement depuis
  le fournisseur à l'étranger (transparence consommateur, réduit aussi le taux de litiges/retours).

## 4. Structure de collections (base de départ)

À ajuster une fois les produits reçus, mais structure Shopify recommandée pour démarrer :
- `Nouveautés`
- `Hoodies & Sweats`
- `T-Shirts`
- `Vestes`
- `Accessoires` (bonnets, casquettes, bijoux, masques)
- `Meilleures ventes` (collection automatique triée par ventes, alimentée après quelques semaines
  de données)

## 5. Roadmap de lancement

1. Upgrader le plan Shopify (le plan trial actuel ne permet pas d'encaisser de vente réelle).
2. Installer DSers, connecter un compte AliExpress fournisseur, configurer la règle de marge
   automatique (§2) avant tout import produit.
3. Importer les premiers produits envoyés par le propriétaire, vérifier que chaque prix respecte
   la règle de marge.
4. Mettre en place thème + logo (`brand/logo.svg`) + collections (§4).
5. Publier les pages légales obligatoires (§3).
6. Activer Shopify Payments (ou Stripe) et tester une commande de bout en bout (achat test →
   vérifier que la commande fournisseur DSers se déclenche automatiquement).
7. Connecter un nom de domaine custom.
8. Lancer l'acquisition (Pinterest/TikTok/Meta ads) une fois le tunnel d'achat validé.
