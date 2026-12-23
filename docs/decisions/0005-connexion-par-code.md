# 0005 — Connexion par code reçu par e-mail

Date : 23 décembre 2026 · Statut : acceptée

## Contexte

Le coach se connecte rarement : l'app le garde connecté. Il faut un moyen simple, sans demande d'aide pour mot de passe oublié.

## Décision

Le coach tape son e-mail et reçoit un code à 6 chiffres. Pas de mot de passe. Le SMS pourra s'ajouter plus tard comme deuxième moyen, sans rien casser.

## Options écartées

- **E-mail et mot de passe** : mots de passe oubliés à gérer, premier motif de demande d'aide.
- **Code par SMS dès la V1** : gain faible (le code reçu par e-mail arrive sur le même téléphone), coût à chaque envoi, fournisseur à brancher et risque de fraude aux envois.
- **SMS seul** : sans e-mail, pas de facture ni de moyen de récupérer le compte si le numéro change.
- **Apple et Google** : à ajouter après le pilote. Proposer Google sur iPhone oblige à proposer aussi Apple.

## Conséquences

- À revoir après les 5 entretiens : si des coachs ne lisent pas leurs mails sur le téléphone, on ajoute le SMS.
