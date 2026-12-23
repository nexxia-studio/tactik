# 0001 — Le mur est autour de l'équipe

Date : 23 décembre 2026 · Statut : acceptée · Ticket : TTK-20

## Contexte

Il faut choisir ce qui sépare les comptes entre eux. C'est le choix le plus cher à changer : toutes les tables et toutes les règles d'accès en dépendent. L'ancien code avait ce cloisonnement faux à la base.

## Décision

Chaque équipe est un coffre fermé. Toute donnée d'équipe porte l'identifiant de son équipe, et la base refuse l'accès à qui n'a pas de lien avec cette équipe. Un coach peut avoir plusieurs équipes, une équipe peut avoir plusieurs coachs (propriétaire ou adjoint). Le club existe au-dessus dès le premier jour.

## Options écartées

- **Le club** : le coach de l'équipe première verrait l'équipe B par défaut. Et le client qui paie est le coach, pas le club.
- **Le coach** : impossible d'ajouter un adjoint ou de passer l'équipe à un successeur sans bricoler.

## Conséquences

- La formule Club se fera en donnant à un responsable de club un accès à plusieurs équipes, sans toucher au mur.
- Un test d'isolation entre deux équipes est obligatoire avant chaque fusion qui touche une table.
