# Parcours SaaS — Tactik

Dernière mise à jour : 28 décembre 2026

## En deux lignes

Une app pour le coach de football amateur : effectif, convocations, présences et composition en cartes au même endroit.
Cadrage et architecture validés, on repart de zéro dans ce repo. Offre, expériences et positionnement posés, aucune preuve réelle à ce jour.

## Phases

| Phase | Statut | Document | Note |
| --- | --- | --- | --- |
| 1. Cadrage | fait | PRODUCT.md, docs/glossary.md | Validé par Antoine le 23 décembre 2026 |
| 2. Validation (bloquante) | en attente de preuve | docs/customer.md, docs/experiments.md, docs/offer.md | Verdict « à confirmer ». Débloquée par 2 pilotes signés. Les phases 3 à 6 peuvent avancer, pas la 8 |
| 3. Marque | en attente de preuve | docs/positioning.md | Brouillon validé par Antoine le 28 décembre 2026. Reste le test des 30 secondes (TTK-56) et l'avis sur la marque (TTK-55) |
| 4. Architecture (bloquante) | fait | docs/architecture.md, docs/decisions/ | Validée par Antoine le 23 décembre 2026. Le test d'isolation se prouve en phase 7 |
| 5. Juridique | à faire | docs/legal.md | Prépare l'accueil futur des mineurs |
| 6. Design | à faire | DESIGN.md | Cartes de joueurs originales |
| 7. Socle | à faire | docs/handoff.md | Kit nexxia-claude-kit à ajouter |
| 8. Modules | à faire | docs/modules/, docs/features/ | 7 modules en V1 |
| 9. Lancement | à faire | docs/launch.md | |
| 10. Mesure | à faire | docs/metrics.md | |

Statuts : à faire · en cours · en attente de preuve · fait · reportée : raison · passée : raison

## Réponses d'entrée

1. Idée et croyance la plus risquée : tout le quotidien du coach dans une app, avec une composition en cartes. Croyance la plus risquée : un coach paie de sa poche pour ça.
2. Pour qui, et comment ils font aujourd'hui : coachs d'équipes premières adultes, P1 à P4. Convocations et annonces par WhatsApp, exercices sur papier, présences de mémoire. Hypothèse d'Antoine, pas encore vérifiée en entretien.
3. Accès à de vrais clients : connaissances dans plusieurs clubs, dont Xhoffraix (P2C), Ster-Francorchamps (P1) et Hombourg (P2B).
4. Preuves existantes : aucune. Rien n'a jamais été en ligne.
5. Usage perso, pilote ou abonnement ; multi-comptes : pilote gratuit saison 2027-2028 pour 2 coachs connus, puis vente par abonnement. Plusieurs clubs dès le premier jour.
6. Web, app installable ou natif : app native iPhone et Android, plus un dashboard web coach.
7. Échéance et temps disponible : bêta avril-juin 2027, reprise de saison mi-juillet 2027. Environ 30 h par semaine.

## Décisions clés

| Date | Phase | Décision | Pourquoi |
| --- | --- | --- | --- |
| 2026-12-23 | 1 | Repartir de zéro dans ce repo, ancien code archivé | Cloisonnement entre clubs, rôles et multi-sport étaient faux à la base. Les écrans servent de maquette |
| 2026-12-23 | 1 | V1 = effectif, séances, convocation, présences, composition, feuille de match | La plus petite chose utile à une équipe pendant un mois |
| 2026-12-23 | 1 | Pas d'écran joueur en V1 | Le coach est le client. La sélection part vers WhatsApp |
| 2026-12-23 | 2 | Calendrier et classement automatiques dans la V1, via VoetbalInBelgië | 100 € par série et par saison, fichiers d'exemple fournis pour développer. Condition de vente d'Antoine |
| 2026-12-23 | 2 | Pas de lecture sauvage des données de la fédération | Usage commercial interdit, et un contact existe à l'Union belge pour négocier proprement |
| 2026-12-23 | 1 | Chimie en deux niveaux | Le niveau complet dépend de statistiques que la V1 n'a pas |
| 2026-12-23 | 1 | App native plutôt qu'installable depuis le navigateur | Usage au bord du terrain, notifications à venir |
| 2026-12-23 | 1 | Le coach paie, deux formules Solo et Solo+ | Vendre à un comité de club prend des mois |
| 2026-12-23 | 1 | Adultes uniquement pour le pilote | Les mineurs attendent le volet juridique |
| 2026-12-23 | 1 | Tactik Stats reporté | Aucun profil public de joueur. À rediscuter après 50 coachs payants |
| 2026-12-23 | 1 | Suivi dans Linear, équipe Tactik (TTK) | Le kit et les skills y créent déjà leurs tickets |
| 2026-12-23 | 2 | Base gratuite, une seule formule payante (Solo) au lancement, Solo+ plus tard | La base est gratuite chez les concurrents. Seule la compo en cartes se vend. Remplace « deux formules Solo et Solo+ » |
| 2026-12-23 | 2 | Prix à tester : Solo à 4,99 € par mois ou 39 € la saison | Bonne affaire selon le panel, sous le prix du marché. À confirmer en entretien |
| 2026-12-23 | 2 | Deux pilotes signent une page datée avant le 31 janvier 2027 | Un engagement réel sans demander d'argent, qui débloque les modules |
| 2026-12-23 | 2 | Précommande maintenue au 1er juillet 2027 | Antoine veut vendre quelque chose de concret. Les entretiens de janvier servent de filet |
| 2026-12-23 | 2 | Calendrier et classement automatiques dans Solo | Avantage belge qui renforce la seule formule payante. Il faut environ 4 abonnés par série pour couvrir la licence |
| 2026-12-23 | 4 | Le mur est autour de l'équipe | Le coach paie, un adjoint ou un successeur doit pouvoir entrer. Fiche 0001 |
| 2026-12-23 | 4 | Un seul code (Expo) pour iPhone, Android et web | Seul à 30 h par semaine, deux apps doubleraient chaque écran. Fiche 0002 |
| 2026-12-23 | 4 | Abonnement pris sur le site web, avec Stripe | Pas de commission des stores, essai et formules déjà prêts chez Stripe. Fiche 0003 |
| 2026-12-23 | 4 | Supabase à Paris, espace Tactik séparé et gratuit jusqu'au pilote | L'espace actuel est plein, aucune vraie donnée à protéger pour l'instant. Fiche 0004 |
| 2026-12-23 | 4 | Connexion par code reçu par e-mail, SMS plus tard si besoin | Pas de mot de passe, pas de coût ni de fraude aux envois. Fiche 0005 |
| 2026-12-23 | 4 | Équipe permanente avec des saisons | L'effectif et l'historique suivent d'une année à l'autre. Fiche 0006 |
| 2026-12-23 | 3 | Le nom Tactik est conservé, avec le site tactik.coach | Antoine tient au nom et possède déjà le domaine. Avis d'un conseil en marques avant le logo et les stores (TTK-55) |
| 2026-12-23 | 3 | Tactik pour la marque, Tactik Coach pour l'app du coach, Tactik Stats pour l'app joueurs et communauté | Une marque, deux apps. Tactik Stats reste reportée. La fiche 0002 (une seule app) est à revoir quand le côté joueur sera cadré |
| 2026-12-28 | 3 | Promesse conservée, angle belge et local pour démarrer | Une app d'ici, pour les coachs de provinciale, face à des apps internationales et génériques |
| 2026-12-28 | 3 | Le calendrier automatique ne se promet pas tant qu'aucun accord écrit n'existe | L'ancrage local repose sur la cible, le lieu et le vocabulaire, pas sur une donnée qu'on n'a pas encore |
| 2026-12-28 | 2 | Ne pas dépendre de VoetbalInBelgië seul pour les données de matchs | Chercher d'autres sources propres (TTK-57). La règle « pas de lecture sauvage » tient |

## En attente de preuve

Le détail des seuils et des règles de décision est dans docs/experiments.md.

| Expérience | Seuil fixé | Qui | Pour quand |
| --- | --- | --- | --- |
| 5 entretiens avec des coachs | 3 sur 5 racontent d'eux-mêmes un fait récent sur au moins 2 des 3 douleurs | Antoine | 31 janvier 2027 |
| Compo montrée en fin d'entretien | 3 sur 5 la demandent ou donnent le nom d'un coach | Antoine | 31 janvier 2027 |
| Pilote signé | 2 coachs signent une page datée | Antoine | 31 janvier 2027 |
| Précommande | 3 coachs inconnus paient Solo | Antoine | 1er juillet 2027 |
| Accord VoetbalInBelgië | Usage en app payante confirmé par écrit | Antoine | 15 janvier 2027 |
| Test des 30 secondes | Une personne extérieure et un coach redisent à quoi sert l'app et pour qui | Antoine | 31 janvier 2027 |

## Prochaines actions

- [ ] Passer le repo en privé (TTK-3)
- [x] Guide d'entretien (TTK-5), dans docs/customer.md
- [ ] 5 entretiens, dont 2 jeunes coachs de P3-P4 (TTK-6)
- [ ] Page de pilote à faire signer aux 2 coachs (TTK-54)
- [ ] Faire valider la TVA par le comptable et vérifier les frais Stripe
- [ ] Mail à VoetbalInBelgië et prise de contact à l'Union belge (TTK-52, TTK-53)
- [x] Architecture : modèle de données et cloisonnement entre équipes (TTK-20)
- [ ] Créer l'espace Supabase Tactik avec deux bases neuves, puis supprimer les deux anciennes (TTK-24, Antoine)
- [ ] Relire les conditions Apple et Google avant le premier envoi aux stores
- [ ] Archiver l'ancien code et ajouter le kit (TTK-28, TTK-29)
- [x] Positionnement : nom, promesse, ton (TTK-15), dans docs/positioning.md
- [ ] Avis d'un conseil en marques sur le nom, avant le logo et les stores (TTK-55, Antoine)
- [ ] Test des 30 secondes de la phrase de positionnement (TTK-56, Antoine)
- [ ] Trouver une deuxième source de données de matchs (TTK-57)
- [ ] Revoir la fiche 0002 (une app ou deux) quand le côté joueur sera cadré

## Repères

- Repo (créé depuis le kit) : nexxia-studio/tactik. Antérieur au kit, qui reste à ajouter.
- Stack retenue : Expo (un seul code iPhone, Android, web), Supabase (Paris), Vercel, Stripe, Resend, Sentry, PostHog (Europe). Détail dans docs/architecture.md.
- Linear (équipe) : Tactik, clé TTK.
- Marque : Tactik. App du coach : Tactik Coach. Site : tactik.coach.
- Production : aucune.
- Base de données : espace Supabase Tactik séparé à créer en phase 7. Les anciennes `tactik-staging` et `tactik-production` sont en pause et seront supprimées par Antoine (TTK-24).
