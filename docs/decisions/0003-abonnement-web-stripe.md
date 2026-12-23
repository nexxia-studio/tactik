# 0003 — Abonnement pris sur le site web, avec Stripe

Date : 23 décembre 2026 · Statut : acceptée · Ticket : TTK-22

## Contexte

Le coach paie une formule Solo ou Solo+, mensuelle ou annuelle, avec 14 jours d'essai. Apple et Google prennent une commission sur les achats faits depuis une app. Antoine a un compte Mollie actif.

Conditions Apple en Europe annoncées en août 2026 ([source](https://www.apple.com/uk/newsroom/2026/08/apple-announces-changes-for-apps-in-the-european-union/)) : 26 % sur un achat dans l'app, 15 % sur un achat fait après un lien depuis l'app (10 % pour les petits éditeurs).

## Décision

Le coach s'abonne dans son navigateur. L'app ne contient ni bouton ni lien d'achat : elle vérifie seulement que le coach est abonné. Le paiement passe par Stripe, qui est le seul à écrire l'état de l'abonnement.

Le pilote étant gratuit, Stripe se branche juste avant la vente.

## Options écartées

- **Achat dans l'app** : commission des stores et deux systèmes de paiement à brancher.
- **Mollie** : compte déjà ouvert et Bancontact natif, mais essai gratuit, changement de formule et espace client à construire à la main.

## Conséquences

- À vérifier avant le premier envoi aux stores : les conditions exactes d'Apple et de Google pour une app sans lien d'achat. Ce cas précis n'est pas tranché par la source ci-dessus.
- TVA et facturation se décident en phase 5.
