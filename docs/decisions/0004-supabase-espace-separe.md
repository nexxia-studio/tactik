# 0004 — Supabase à Paris, dans un espace Tactik séparé

Date : 23 décembre 2026 · Statut : acceptée · Ticket : TTK-24

## Contexte

Les deux bases Tactik créées en mars 2026 (`tactik-staging`, `tactik-production`) sont en pause. L'espace Supabase actuel est gratuit et ses deux places actives sont prises par un autre projet. Les bases en pause ne comptent pas dans cette limite : les remplacer ne libère rien. On repart de zéro, leur contenu n'est pas repris.

## Décision

Antoine crée un espace Supabase gratuit réservé à Tactik, région Paris, avec deux bases neuves : test et production. On passe au plan payant juste avant l'arrivée des coachs pilotes, pour les sauvegardes et l'absence de mise en pause. Antoine supprime les deux anciennes bases une fois les nouvelles en place.

## Options écartées

- **Passer l'espace actuel en payant tout de suite** : un coût mensuel sans aucune vraie donnée à protéger.

## Conséquences

- La création de l'espace se fait en phase 7 (socle). Rien ne presse avant.
- Claude ne supprime aucune base : une base supprimée ne se récupère pas.
