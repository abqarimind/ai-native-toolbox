# FacturNorm
type: connecteur
catégorie: pilotage
résumé: Contrôle qu’une facture électronique respecte la norme EN 16931 (Factur-X, XRechnung) et explique les erreurs, par un serveur distant.
lien: https://facturnorm.com/
prix: gratuit avec limite
montant: Pack Starter à 19 € les 15 exports sur le site facturnorm.com ; tarif propre au serveur MCP non vérifié
relevé: 2026-12-10
balises: facture-electronique, factur-x, en16931, siren, conformite
éditeur: entreprise
éditeur nom: SINOEV LTD, selon le README
open source: oui
licence: MIT, pour le dépôt du serveur MCP et du pont local ; code du service distant non vérifié
statut: à essayer
vérifié: 2026-12-10
rôle:
étapes conseillées:
accès: lecture
hébergement: distant
compte: non
quota: 20 vérifications gratuites par jour et par IP, selon le README lu le 2026-12-10

## Pertinence
date: 2026-12-10
auteur: Archiviste (à valider)
pourquoi: Repère les erreurs Factur-X avant l’envoi et les explique en français.
pas si: Tu as une vraie facture à contrôler : sa confidentialité n’est pas vérifiée.
avis: Test du 2026-12-10, sans clé : 7 outils listés ; numéros SIREN vérifiés et erreur Factur-X expliquée en français, justes ; un XML vide donne une erreur claire. Pas de réponse pour check_eu_vat_id (délai de 30 s, non diagnostiqué), et pas encore essayé sur une vraie facture valide.
source: https://github.com/eliovermeer/facturnorm-en16931-mcp

## Pertinence
date: 2026-12-10
auteur: Archiviste (à valider)
avis: L’éditeur promet des serveurs dans l’UE sans conservation des fichiers (README et site, lus le 2026-12-10) : promesse non vérifiée, alors que le serveur distant reçoit le XML de la facture ; à réserver à des factures fictives. L’éditeur est la seule source (pas de retour tiers, dépôt à 0 étoile, un seul post, d’un compte créé le 2026-12-06), et le service n’est pas une plateforme agréée.
source: https://github.com/eliovermeer/facturnorm-en16931-mcp
