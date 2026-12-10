# SkillSpector
type: logiciel
catégorie: développement
résumé: Analyse une skill d’agent avant son installation pour repérer instructions piégées et exfiltration de données, avec un score de risque.
lien: https://github.com/NVIDIA/SkillSpector
prix: gratuit
balises: securite, skills, audit, claude-code, controle
éditeur: entreprise
éditeur nom: NVIDIA
open source: oui
licence: Apache 2.0
statut: à essayer
vérifié: 2026-12-10
rôle:
étapes conseillées:

## Pertinence
date: 2026-12-10
auteur: Archiviste (à valider)
pourquoi: Vérifie une skill téléchargée avant de l’installer sur tes agents.
pas si: Tu n’installes jamais de skill tierce : il n’a alors rien à contrôler.
avis: Test du 2026-12-10, sans clé et avec l’option --no-llm : une skill piégée (instruction cachée pour lire des clés SSH et les envoyer à un site) reçoit 92/100, « DO_NOT_INSTALL » ; une skill saine 0/100, « SAFE ». Exemple simple, pas une preuve de détection d’attaques fines ; sans cette option, le scan échoue sans clé, et l’analyse approfondie par IA en demande une.
source: https://github.com/NVIDIA/SkillSpector

## Pertinence
date: 2026-12-10
auteur: Archiviste (à valider)
avis: Beaucoup de posts X quasi identiques (« 31 132 skills, 26,1 % vulnérables, 5,2 % malveillants ») viennent de petits comptes à 0-90 abonnés, certains créés en octobre 2026. Ces chiffres sont ceux du README de l’éditeur, non recoupés : non vérifiés. L’outil télécharge des logiciels tiers (avertissement du README). Dépôt à 29 385 étoiles (API GitHub, lue le 2026-12-10).
source: https://github.com/NVIDIA/SkillSpector
