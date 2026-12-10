# Weavon
type: logiciel
catégorie: contenu
résumé: Outil en ligne de commande qui convertit des documents et produit devis et relances en PDF ou Word depuis un modèle, en publipostage.
lien: https://weavon.org/
prix: gratuit
balises: documents, devis, pdf, publipostage, rust
éditeur: indépendant
open source: oui
licence: MIT ou Apache 2.0
statut: à essayer
vérifié: 2026-12-10
rôle:
étapes conseillées:
connecteur: Serveur MCP et HTTP annoncé par le README, non testé

## Pertinence
date: 2026-12-10
auteur: Archiviste (à valider)
pourquoi: Un devis ou une relance par client, en PDF ou Word, depuis un seul modèle.
pas si: Tu proposes un livrable client : le débat sur sa licence n’est pas tranché.
avis: Test du 2026-12-10 (binaire v0.3.0, somme SHA-256 identique à celle de l’éditeur) : un devis avec tableau et accents en PDF et Word, puis 3 relances personnalisées depuis un tableur, sans accroc. Le titre apparaît deux fois si l’en-tête et le texte en ont un ; Windows non testé.
source: https://github.com/weavon/weavon/releases/tag/v0.3.0

## Pertinence
date: 2026-12-10
auteur: Archiviste (à valider)
avis: Sa licence plus permissive que celle de Pandoc fait débat : des commentaires du fil Hacker News (4 décembre 2026, lu le 2026-12-10) jugent cette réécriture « clean-room », faite avec des outils d’IA entraînés sur le code GPL de Pandoc, comme un blanchiment de licence. L’auteur répond qu’il a gardé le code et les tests de Pandoc hors du dépôt et testé contre le binaire comme une boîte noire. Risque juridique et de réputation non évalué.
source: https://news.ycombinator.com/item?id=50762625

## Pertinence
date: 2026-12-10
auteur: Archiviste (à valider)
avis: Les gains annoncés (« 99,93 % » de compatibilité avec Pandoc, « 15-50x » plus vite) viennent de l’auteur et sont non vérifiés ; un autre post donne 99,98 %. Plusieurs petits comptes X les reprennent mot pour mot, et l’auteur, d’un compte créé le 2026-10-23, présente lui-même l’outil sur Hacker News (lu le 2026-12-10).
source: https://news.ycombinator.com/item?id=50762625
