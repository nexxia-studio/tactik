# Offre et prix — Tactik

Dernière mise à jour : 23 décembre 2026. Ce sont des prix à tester, pas des prix définitifs.

## Sur quoi porte le prix

Par coach. L'abonnement est attaché au coach et ouvre les équipes dont il est propriétaire, un adjoint ne paie pas (voir [architecture.md](architecture.md)). Le club paiera plus tard, avec la formule Club.

Le coach s'abonne sur le site web, avec Stripe, pas dans l'app (fiche [0003](decisions/0003-abonnement-web-stripe.md)).

## Formules

| Formule | Contenu | Prix à tester |
| --- | --- | --- |
| Gratuit | Effectif, séances, matchs saisis à la main, convocation, présences, pour une équipe | 0 € |
| Solo | Compo en cartes, chimie, export en image, bilan de présences, feuille de match, calendrier et classement automatiques | 4,99 € par mois ou 39 € la saison, 14 jours d'essai |
| Solo+ | Plus tard. Contenu à décider | 9,99 € par mois |

Pourquoi une base gratuite : convocations et présences sont gratuites chez les concurrents. Faire payer la base, c'est se battre contre du gratuit sur les trois quarts du produit. Le gratuit remplit l'app, la compo fait payer.

## Calendrier et classement automatiques : dans Solo

Décidé par Antoine le 23 décembre 2026. C'est un avantage belge que les apps étrangères n'ont pas, et il renforce la seule formule payante.

- Coût : licence VoetbalInBelgië à 100 € par série et par saison, activée série par série.
- Un abonné Solo à la saison laisse environ 31 €. Il faut donc environ 4 abonnés Solo dans une même série pour couvrir sa licence. En dessous, la série coûte plus qu'elle ne rapporte : c'est un coût d'acquisition assumé.
- Risque : il n'existe pas d'accès direct et fiable aux données. Tout repose sur l'accord écrit de VoetbalInBelgië (expérience 4 dans [experiments.md](experiments.md)). Sans lui, le calendrier automatique sort de Solo et la saisie à la main reste la seule voie.
- Options écartées : dans Solo+ (deux niveaux payants dès la V1), dans Gratuit (100 € par série sans revenu en face).

## Pilote

Solo gratuit pour la saison 2027-2028 pour 2 coachs connus, adultes uniquement. Antoine encode l'effectif à leur place au démarrage. Engagement écrit à obtenir avant le 31 janvier 2027, voir [experiments.md](experiments.md).

## Concurrence

Prix publics relevés le 23 décembre 2026.

| App | Ce qu'elle fait | Prix | Source |
| --- | --- | --- | --- |
| Spond | Calendrier, messages, présences | Gratuit pour ces fonctions | [spond.com](https://www.spond.com/news-and-blog/most-affordable-team-management-app/) |
| SportEasy | Convocations, présences, compos, stats | Gratuit en standard. Premium à 9,99 € par mois pour toute l'équipe, avec le bilan d'assiduité | [App Store](https://apps.apple.com/FR/app/id599931266) |
| Heja | Gestion d'équipe, joueurs illimités | Gratuit. Pro à 14,99 € par mois ou 99,99 € par an, par équipe, avec les stats de présence (prix de l'App Store italien) | [App Store](https://apps.apple.com/it/app/heja/id1157335714), [heja.io](https://heja.io/pricing) |
| My Coach Football | Effectif, convocations, stats, séances | Gratuit | [App Store](https://apps.apple.com/us/app/-/id1004610095) |
| Footastic | Joueurs, matchs et entraînements pour le staff | Gratuit | [App Store](https://apps.apple.com/is/app/footastic/id6451921488) |
| Créateurs de cartes de joueurs | Cartes à partir de photos, compo dans quelques formations, pour les fans | Gratuit avec achats intégrés | [App Store](https://apps.apple.com/app/id6450124871) |
| CoAtch | Préparation de séances | 17,99 € par mois, 79,99 € la saison, 129,99 € par an | [App Store](https://apps.apple.com/fr/app/coatch/id6760474593) |
| Freekick | Non vérifié : site inaccessible le 23 décembre 2026, aucun prix public trouvé | À vérifier | TTK-4 |

Ce qu'on en retient :

- La base (convocations, présences) est gratuite partout, souvent avec un écran joueur.
- Aucune app trouvée ne réunit un vrai effectif et une compo en cartes. Recherche non exhaustive.
- Le marché facture environ 10 € par mois ou 100 € par an, par équipe.
- Ce que les autres font payer, c'est le bilan de présences.
- Le forfait saison existe déjà ailleurs.

## Objections et réponses

| Objection | Réponse de l'offre |
| --- | --- |
| « WhatsApp fait déjà le boulot » | La base est gratuite et le message de convocation part vers le groupe WhatsApp |
| « Ce n'est pas à moi de payer » | 39 € la saison, et rien à payer pour la base |
| « Il existe des apps gratuites » | Aucune n'a le calendrier et le classement de ta série, ni la compo en cartes |
| « Encoder, c'est du travail en plus » | Effectif encodé par Antoine pour les pilotes, calendrier automatique |

## Ce qu'il reste par abonné

Estimation, à faire valider par le comptable. L'abonnement est pris sur le web : pas de commission des stores, seulement les frais de Stripe, comptés ici à 1,5 % plus 0,25 € par paiement (à vérifier sur la grille de Stripe).

| Prix payé | Après TVA de 21 % | Après frais de Stripe |
| --- | --- | --- |
| 4,99 € par mois | 4,12 € | environ 3,80 € |
| 39 € la saison | 32,23 € | environ 31 € |
| 9,99 € par mois | 8,26 € | environ 7,85 € |

Les 0,25 € fixes pèsent lourd sur un paiement mensuel de 4,99 € : le forfait saison est plus rentable. À 4,99 € par mois, il faut environ 265 coachs payants pour sortir 1 000 € net par mois, avant la licence de données.

## À vérifier, et auprès de qui

- TVA applicable et régime de l'entreprise : comptable.
- Frais réels de Stripe, abonnements compris : grille de Stripe.
- Conditions d'Apple et de Google pour une app sans lien d'achat : à relire avant le premier envoi aux stores (fiche 0003).
- Prix finaux : les quatre questions de prix posées aux cinq coachs en entretien.
