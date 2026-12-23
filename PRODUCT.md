# Tactik

Cadrage validé par Antoine le 23 décembre 2026. Cette page fait foi : ce qui n'y figure pas n'est pas dans la version 1.

## Problème

Le coach amateur jongle entre WhatsApp, papier et mémoire pour convoquer, noter les présences et faire son équipe. Rien n'est au même endroit, et rien ne résiste à un bord de terrain en hiver.

## Utilisateur

Le coach d'une équipe première adulte de football provincial (P1 à P4), province de Liège d'abord. Il paie lui-même.

## Promesse

Tout le quotidien du coach dans une seule app, avec une composition en cartes qui donne envie de la montrer.

WhatsApp reste le canal de groupe : ce n'est pas pour le remplacer qu'un coach paie.

## Version 1

- **Effectif** : le coach crée ses joueurs, avec poste préféré et secondaire.
- **Séances** planifiées par le coach.
- **Calendrier et classement automatiques** pour les matchs de championnat, via une licence VoetbalInBelgië. Dernier module de la V1. Le coach garde la main pour les amicaux et pour corriger.
- **Convocation** : joueurs présents par défaut, message prêt à envoyer au groupe WhatsApp.
- **Présences** cochées au bord du terrain.
- **Composition** : deux ou trois compositions en cartes, avec chimie de niveau 1, exportées en image.
- **Feuille de match** : score, buteurs, passeurs.
- **Page fondateur** : un curseur par critère de chimie.

## Hors périmètre

- Écran joueur, exercices, amendes, statistiques de joueurs.
- Données venant directement de la fédération : à négocier avec l'Union belge.
- Mineurs, formule Club, Tactik Stats, super-dashboard, autres sports.

## Décisions prises

| Sujet | Décision |
| --- | --- |
| Code existant | On repart de zéro dans ce repo, l'ancien code est archivé |
| Support | Une seule app native iPhone et Android, plus un dashboard web coach |
| Joueurs | Pas d'écran joueur en V1, la sélection part vers WhatsApp |
| Convocation | Présent par défaut, pas de réponse attendue |
| Chimie | Deux niveaux : simple en V1, enrichie quand les feuilles de match existent |
| Réglage de la chimie | Une page de curseurs réservée au fondateur |
| Multi-sport | Sport, postes, formations et critères de chimie sont des réglages. Écrans 100 % football |
| Qui paie | Le coach. Le club plus tard, avec la formule Club |
| Formules | Base gratuite pour une équipe. Solo au mois ou à la saison, 14 jours d'essai, avec la compo en cartes et le calendrier automatique. Solo+ plus tard. Détail dans docs/offer.md |
| Pilote | Gratuit saison 2027-2028 pour 2 coachs connus, adultes uniquement |
| Données de matchs | Licence VoetbalInBelgië, 100 € par série et par saison, activée série par série. La saisie par le coach reste le filet |
| Tactik Stats | Reporté, sans profil public de joueur |
| Environnements | Test puis production, toujours dans cet ordre |
| Paiement | Stripe, abonnement pris sur le site web, jamais dans l'app |
| Connexion | Code reçu par e-mail, sans mot de passe |
| Langues | Français et anglais dès le départ |

## Réussite

Deux équipes pilotes utilisent l'app chaque semaine pendant un mois, et 3 coachs qu'Antoine ne connaît pas précommandent avant le 1er juillet 2027.

## Questions ouvertes

| Question | Qui | Ticket |
| --- | --- | --- |
| Accord écrit de VoetbalInBelgië pour un usage en app payante | Antoine | TTK-52 |
| Partenariat de données avec l'Union belge | Antoine | TTK-53 |
| Prix de Solo : 4,99 € par mois ou 39 € la saison à tester en entretien | Antoine | TTK-11 |
| Ce qu'on reprend de Freekick | Antoine | TTK-4 |

L'architecture est dans [docs/architecture.md](docs/architecture.md). Le vocabulaire du projet est dans [docs/glossary.md](docs/glossary.md), le suivi du parcours dans [docs/journey.md](docs/journey.md).
