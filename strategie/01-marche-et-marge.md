# [Nom provisoire] — marché, marge, légal, collections

> Remplace `strategie/01-marche-et-marge.md` de l'ancien projet Zeroframe. Zeroframe est abandonné ;
> ce document couvre la nouvelle activité lifestyle (fitness / développement personnel / tarot &
> astrologie) exploitée sur la même boutique Shopify (`1w1ev1-tw.myshopify.com`).

## 1. Marché

Trois niches réunies sous **une seule marque lifestyle**, plutôt que trois boutiques séparées :

- **Fitness** (accessoires : massage gun, bandes de résistance, tapis de yoga, sac magnétique
  gym). Marché saturé côté gros équipement, mais les **petits accessoires "TikTok made me buy
  it"** restent un segment porteur pour le dropshipping : achat impulsif, prix bas à moyen, poids
  léger (port raisonnable), fort potentiel UGC (démonstration vidéo courte).
- **Développement personnel** (journaux guidés, cartes d'affirmations, vision boards). Segment
  tiré par le contenu "morning routine" / "goal setting" très présent sur TikTok, marge correcte
  sur produits papier/carton légers, faible risque de casse au transport.
- **Tarot & astrologie** (jeux de tarot/oracle, bijoux à pierres, boules de cristal de poche).
  Un des segments les plus performants organiquement sur TikTok ("tirage du jour", spiritualité
  grand public) — mais concurrence directe forte (nombreuses petites boutiques spécialisées) et
  risque de tomber dans l'esthétique "ésotérique cliché" si le design n'est pas maîtrisé.

Point de vigilance stratégique : ces trois niches n'ont **pas la même intention d'achat** (sport =
utilitaire, dev perso = aspirationnel, tarot = émotionnel/divertissement). La cohérence de marque
ne peut pas venir du produit — elle doit venir du **positionnement** (mieux-être / amélioration de
soi au sens large) et d'une **identité visuelle unique et premium** qui évite les codes trop
sectoriels de chaque niche (pas de violet ésotérique, pas d'orange fluo sport). Voir
`02-prompt-theme-shopify.md` pour la traduction en direction artistique.

Concurrence : boutiques dropshipping généralistes "bien-être"/"spiritualité" déjà nombreuses sur
Shopify, faible barrière à l'entrée. Différenciation réaliste : exécution UX/marque nettement
au-dessus de la moyenne du secteur (voir palette et structure de thème dans `02-...md`), et
alignement fort avec un compte TikTok déjà existant (14K abonnés) plutôt qu'une acquisition pub
pure — l'organique TikTok est historiquement le canal le plus efficace sur ces trois niches.

À valider avant d'investir en pub : quelle niche devient réellement le moteur (le brief désigne
Fitness comme priorité business — marge la plus élevée sur les 4 produits actuels — à confirmer
une fois les coûts CJ Dropshipping réels connus, la marge affichée aujourd'hui est provisoire).

## 2. Règle de marge — jamais vendre à perte

**Formule à appliquer à chaque produit importé (configurée comme règle automatique dans l'app
CJ Dropshipping, section pricing rules) :**

```
prix_vente = arrondi_99( (cout_produit_fournisseur + frais_port_fournisseur) × 2.5 )
```

- Multiplicateur plancher : **×2,5**. En dessous de ×2,2 sur le coût total fournisseur (produit +
  port), le produit n'est pas publié.
- Frais à couvrir sur la marge brute avant marge nette : Shopify Payments/Stripe (~2,9 % + 0,30 €),
  abonnement CJ Dropshipping si plan payant utilisé. Marge nette cible : au moins 25 % du prix de
  vente après tous les frais.
- **Resynchronisation automatique obligatoire** (fonction native de l'app CJ Dropshipping) : si le
  fournisseur augmente son prix ou passe en rupture, l'app doit mettre à jour ou désactiver le
  produit automatiquement — jamais de prix Shopify figé manuellement sans lien avec le coût réel.
- Ne jamais publier un produit dont le fournisseur CJ a une note vendeur/avis insuffisants ou un
  historique de délais imprévisibles.

⚠️ **Statut actuel des 12 produits en brouillon** : ils portent des prix provisoires (19,90 € à
79,90 €) fixés avant le choix définitif d'un fournisseur CJ Dropshipping par produit. Ces prix
n'ont **pas encore été passés par la règle ci-dessus** — ne pas publier tel quel. Dès qu'un
fournisseur CJ est choisi pour un produit, recalcule le prix avec la formule et republie.

## 3. Obligations légales (vente en France/UE)

Obligatoire avant la première vente réelle :
- **Mentions légales** (identité de l'exploitant, hébergeur, contact).
- **CGV** précisant explicitement : délais de livraison réalistes (produits expédiés depuis l'Asie
  via CJ Dropshipping — annoncer 1 à 3 semaines, pas les délais Shopify par défaut), modalités de
  retour, garantie légale de conformité.
- **Droit de rétractation** de 14 jours (Code de la consommation) — le dropshipping ne dispense
  pas de cette obligation.
- **Politique de confidentialité RGPD** (données clients, cookies, pixels pub Meta/TikTok/Google).
- **TVA** : si vente à des particuliers dans l'UE au-delà du seuil de 10 000 €/an de ventes
  intracommunautaires à distance, régime **OSS (One Stop Shop)** à mettre en place plutôt que de
  facturer la TVA française à tous les pays UE.
- Mentionner clairement le mode d'expédition (envoi direct fournisseur, origine Asie) —
  transparence consommateur, réduit aussi le taux de litiges/retours.

## 4. Collections et nettoyage de la boutique

État actuel côté Shopify (vérifié via l'API Admin) :

**À conserver / déjà correct :**
- `Fitness` (handle `fitness`) — 4 produits brouillon.
- `Développement Personnel` (handle `developpement-personnel`) — 4 produits brouillon.
- `Tarot & Astrologie` (handle `tarot-astrologie`) — 4 produits brouillon.
- `Meilleures ventes` (handle `meilleures-ventes`) — vide, à alimenter automatiquement une fois
  des ventes réelles enregistrées (réutilisable pour la section bestsellers du thème).
- `Page d'accueil` (handle `frontpage`) — collection technique Dawn, à garder mais vérifier son
  contenu (contenait un produit Zeroframe archivé au moment de l'audit).

**À nettoyer avant lancement (héritage Dawn par défaut + ancien projet Zeroframe) :**
- `Nouveautés` (`nouveautes`), `Hoodies & Sweats` (`hoodies-sweats`), `Vestes` (`vestes`),
  `Accessoires` (`accessoires`) — vides, collections démo par défaut du thème Dawn, jamais
  utilisées.
- `T-Shirts` (`t-shirts`) — contient encore 4 produits Zeroframe (streetwear anime).
- 5 produits vendor "Zeroframe" (tags `anime`/`streetwear`) — la majorité déjà archivée ; les
  brouillons restants doivent être archivés ou supprimés pour ne plus jamais apparaître en
  publication (fait automatiquement pour les brouillons restants lors du passage Claude Code qui a
  rédigé ce document — vérifier qu'aucun produit Zeroframe n'est `ACTIVE`).

Aucun outil d'intégration actuel ne permet de **supprimer** collections/produits (seulement
créer/archiver/mettre à jour) : la suppression des collections démo vides doit se faire à la main
depuis l'admin Shopify (Produits → Collections).

## 5. Roadmap de lancement

1. **Confirmer le nom de marque définitif** et remplacer "Ma boutique" (nom Shopify actuel) et
   `brand/logo.svg` (encore le logo Zeroframe, masque oni — sans rapport avec la nouvelle activité).
2. Upgrader le plan Shopify (le plan **trial** actuel ne permet pas d'encaisser de vente réelle).
3. Installer l'app CJ Dropshipping, connecter un fournisseur par produit, configurer la règle de
   pricing automatique (§2) — puis **revalider les 12 prix actuels** avant toute publication.
4. Développer le thème (brief complet dans `02-prompt-theme-shopify.md`) via `shopify theme dev`
   en local.
5. Nettoyer les collections/produits démo et Zeroframe restants (§4 — manuel, admin Shopify).
6. Publier les pages légales obligatoires (§3).
7. Activer Shopify Payments (ou Stripe) et tester une commande de bout en bout (achat test →
   vérifier que la commande fournisseur CJ Dropshipping se déclenche automatiquement).
8. Connecter un nom de domaine custom.
9. Lancer l'acquisition : priorité organique TikTok (compte 14K abonnés déjà actif), puis pubs
   courtes une fois le tunnel d'achat validé.
