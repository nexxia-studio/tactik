# Architecture Tactik

Validée par Antoine le 23 décembre 2026. Les mots sont ceux de [glossary.md](glossary.md). Chaque choix difficile à défaire a sa fiche dans [decisions/](decisions/).

## Le mur

Chaque équipe est un coffre fermé. Un compte ne peut ni lire ni modifier les données d'une équipe à laquelle il n'a pas accès. Ce n'est pas l'app qui filtre : c'est la base de données qui refuse, ligne par ligne.

Règle de construction : toute donnée d'équipe porte l'identifiant de son équipe, obligatoire. Une table d'équipe sans cette colonne et sans règle d'accès ne sort pas.

## Les objets

### Dans le coffre de l'équipe

| Objet | Ce que c'est | Lié à |
| --- | --- | --- |
| Équipe | Le groupe qui dure d'une saison à l'autre | Un club, un sport |
| Saison | Une période de l'équipe (2027-2028) | Une équipe, une série de championnat si elle est activée |
| Accès | Le lien entre un coach et une équipe, avec un rôle : propriétaire ou adjoint | Un coach, une équipe |
| Joueur | Une fiche créée par le coach, sans compte. Pourra être reliée à un compte quand l'écran joueur existera | Une équipe |
| Effectif | Les joueurs d'une saison, avec poste préféré et poste secondaire | Une saison, des joueurs |
| Séance | Un entraînement planifié | Une saison |
| Match | Une rencontre : championnat (importée) ou amical (saisie). Le coach peut corriger | Une saison |
| Convocation | Les joueurs retenus pour une séance ou un match, présents par défaut | Une séance ou un match |
| Présence | Le statut d'un joueur à une séance ou un match | Un joueur, une séance ou un match |
| Composition | Le placement des joueurs sur le terrain, deux ou trois par match | Un match, une formation |
| Carte | La place d'un joueur dans une composition | Une composition, un joueur |
| Feuille de match | Score, buteurs, passeurs | Un match |

La chimie n'est pas stockée comme un objet : elle est calculée à partir des cartes voisines, de l'effectif et des feuilles de match, avec les critères réglés par le fondateur.

### Hors des coffres

| Objet | Ce que c'est | Qui lit | Qui écrit |
| --- | --- | --- | --- |
| Coach | Un compte, identifié par son e-mail | Lui-même | Lui-même |
| Club | L'organisation au-dessus des équipes. Simple étiquette en V1, prête pour la formule Club | Les coachs de ses équipes | Le propriétaire d'une de ses équipes |
| Abonnement | La formule du coach (Solo, Solo+), son état, sa période | Le coach concerné | Stripe uniquement, jamais l'app |
| Sport, postes, formations | Les réglages qui rendent le cœur multi-sport | Tous les coachs | Le fondateur |
| Critères de chimie | Un curseur par critère | Tous les coachs | Le fondateur |
| Séries, calendrier, classement | Les données de championnat importées | Tous les coachs | L'import quotidien |

## Les frontières

1. **Équipe.** Tout ce qui est « dans le coffre » n'est visible que par les coachs qui ont un accès à cette équipe.
2. **Propriétaire et adjoint.** L'adjoint fait tout le quotidien. Seul le propriétaire invite, retire un coach, supprime l'équipe.
3. **Abonnement.** Il est attaché au coach, pas à l'équipe. Il ouvre les équipes dont ce coach est propriétaire. Un adjoint ne paie pas.
4. **Données communes.** Réglages de sport et données de championnat sont en lecture seule pour tout le monde. Elles ne contiennent aucune donnée d'équipe.
5. **Fondateur.** Un rôle à part, pour la page de réglages. Il ne passe pas par les accès d'équipe.
6. **Joueurs.** Une fiche joueur ne porte que nom, postes et ce que la V1 demande. Aucune donnée de santé, aucun profil public, pas de mineurs avant la phase juridique.

## Les services

| Besoin | Choix | Note |
| --- | --- | --- |
| App iPhone, Android et web | Un seul code, avec Expo | Le dashboard web est la même app sur grand écran |
| Données, connexion, règles d'accès | Supabase, région Paris | Espace Tactik séparé de GymBook |
| Site web | Vercel | Une preview par branche |
| Connexion | Code à 6 chiffres reçu par e-mail | SMS possible plus tard, sans rien casser |
| E-mails | Resend | Code de connexion d'abord |
| Paiement | Stripe, abonnement pris sur le site web | Branché avant la vente, pas avant le pilote |
| Suivi d'erreurs | Sentry | |
| Mesure d'usage | PostHog, hébergement européen | |
| Suivi du projet | Linear, équipe Tactik (TTK) | |

### Ce qui tourne hors de Vercel

- **Import des matchs** : une tâche quotidienne côté Supabase lit les fichiers VoetbalInBelgië et met à jour séries, calendrier et classement.
- **Messages de Stripe** : reçus côté Supabase, ils mettent à jour l'abonnement.
- **Image de la composition** : fabriquée dans l'app, sur le téléphone.

## Règles fixes

- Hébergement en Europe.
- Montants en centimes, jamais de nombre à virgule.
- Heures stockées en temps universel, affichées à l'heure belge.
- On n'efface pas : on archive (joueur parti, équipe fermée).
- Deux environnements, test puis production, toujours dans cet ordre.
- Changements de base uniquement par ajout, compatibles avec la version en ligne. Un changement appliqué ne se modifie plus.
- Avant chaque fusion qui touche une table : le test « l'équipe A ne voit pas l'équipe B » passe.
- Aucun secret dans le repo ni dans une conversation.

## Ce qui reste ouvert

| Sujet | Quand | Ticket |
| --- | --- | --- |
| Créer l'espace Supabase Tactik et les deux bases neuves | Phase 7 | TTK-24 |
| Relire les conditions Apple et Google avant l'envoi aux stores | Avant le premier envoi | |
| Accord écrit VoetbalInBelgië pour une app payante | 15 janvier 2027 | TTK-52 |
| Mineurs : consentement, données, parents | Phase 5 | |

## Décisions

| N° | Décision |
| --- | --- |
| [0001](decisions/0001-mur-par-equipe.md) | Le mur est autour de l'équipe |
| [0002](decisions/0002-un-seul-code.md) | Un seul code pour iPhone, Android et web |
| [0003](decisions/0003-abonnement-web-stripe.md) | Abonnement pris sur le site web, avec Stripe |
| [0004](decisions/0004-supabase-espace-separe.md) | Supabase à Paris, dans un espace Tactik séparé |
| [0005](decisions/0005-connexion-par-code.md) | Connexion par code reçu par e-mail |
| [0006](decisions/0006-equipe-et-saisons.md) | Une équipe permanente, avec des saisons |
