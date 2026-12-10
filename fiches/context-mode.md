# context-mode
type: plugin
catégorie: développement
résumé: Plugin local qui garde la sortie des outils hors du contexte d’un agent de code, par un bac à sable et une recherche SQLite.
lien: https://github.com/mksglu/context-mode
prix: gratuit
balises: claude-code, contexte, sessions, sqlite, cout
éditeur: indépendant
éditeur nom: Mert Koseoglu
open source: non
statut: à essayer
vérifié: 2026-12-10
rôle:
étapes conseillées: developpement/build
contenu: Un serveur MCP et des hooks pour plusieurs agents de code, selon le README ; licence Elastic License 2.0 (code accessible, pas open source) ; liste exacte non vérifiée.

## Pertinence
date: 2026-12-10
auteur: Archiviste (à valider)
pourquoi: Peut alléger le contexte des longues sessions, mais le gain mesuré reste modeste.
pas si: Tu comptes sur le « 99 % » annoncé : les mesures indépendantes lues sont bien plus basses.
avis: Pas testé chez nous (il demande un compte Claude Code actif). Une mesure indépendante lue le 2026-12-10 donne 0,0 % d’économie en version 1.0.169, et 15,4 % en 2.2.0 sur une session réelle de 2 jours avec consigne dans CLAUDE.md (11 et 21 novembre 2026) ; une autre estime un coût 2,2 fois plus élevé en 1.0.169 (24 octobre 2026).
source: https://t-cr.jp/article/7gfres1964p5k3v

## Pertinence
date: 2026-12-10
auteur: Archiviste (à valider)
avis: Le README annonce 99,4 % d’octets gardés hors du contexte (mesure de l’éditeur sur la version 2.0.0-next.23, 2026-11-01), non reproduite. Des posts X de comptes très récents (par exemple créé le 2026-12-10, 2 abonnés) répètent « 98 % » et « 1,1 M de téléchargements npm » : non vérifié. Dépôt à 35 757 étoiles (API GitHub, lue le 2026-12-10).
source: https://github.com/mksglu/context-mode
