# 0002 — Un seul code pour iPhone, Android et web

Date : 23 décembre 2026 · Statut : acceptée

## Contexte

Le cadrage demande une app native et un dashboard web pour le coach. Antoine est seul, à environ 30 h par semaine, avec une bêta visée entre avril et juin 2027.

## Décision

Une seule app, construite avec Expo, qui sort sur iPhone, Android et navigateur. Le dashboard web est la même app sur grand écran.

On s'écarte ici du point de départ habituel (React pour le web) : le produit demande une app native, et deux apps séparées doubleraient chaque écran.

## Options écartées

- **Deux apps séparées** : chaque écran se construit et se corrige deux fois.
- **Web d'abord, natif ensuite** : plus rapide, mais contraire à la décision du cadrage (usage au bord du terrain, notifications à venir).

## Conséquences

- Les écrans sont pensés téléphone d'abord, puis adaptés au grand écran.
- Si le web demande un jour des pages très différentes (site public, Tactik Stats), ce sera un site à part, branché sur les mêmes données.
