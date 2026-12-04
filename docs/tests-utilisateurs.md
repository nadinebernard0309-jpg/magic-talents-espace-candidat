# Tests utilisateurs – E15 (Magic Talents, Projet 5)

Mis à jour le 03/12/2026. Document complet (fiche testeur, protocole, critères) : https://claude.ai/artifact/9UQKdRwxVHZXqpX8JR4sFH
Feuille de résultats : https://claude.ai/artifact/3hFu1us2AEaS1KfrnWRWBd

## Cadre
- 5 testeurs : T1 à T3 candidats (sam. 05/12), T4 et T5 recruteurs (dim. 06/12), 20 min chacun.
- Version **reliée à Make** (badge « Connecté à Make · 6/6 »), pas `?demo=1`.
- Adresses e-mail = boîte de test de Nadine avec alias `+ut1`, `+ut2`, `+ut3` : aucun e-mail chez un tiers.
- Aucune suppression pendant les tests ; suppressions à la fin, avec l'accord de Nadine.

## Tâches
| N° | Tâche | Réussie si… |
|---|---|---|
| C1 | Job d'été compatible week-ends, postuler | Offre attractions (OFF-ACC-01), dossier envoyé avec CV < 5 min, N° noté |
| C2 | Diplôme pour être serveur ? (chatbot) | « CAP restauration ou équivalent, ou 3 mois d'expérience » + source |
| C3 | Où en est votre dossier ? (après CV LU) | Étape 2 « CV en cours d'étude » comprise sans aide |
| C4 | Que deviennent vos données ? | Page « Vos données » trouvée, 12 mois ou suppression cités |
| C5 | Réservez votre entretien (après INVITER) | « C'est réservé ! », étape 4, 2 e-mails reçus |
| R1 | Dossier le plus prioritaire | DLP-0007 : CV LU puis INVITER, 2 boutons sans aide |
| R2 | Pourquoi Thomas Nguyen est « à vérifier » ? | DLP-0004 : anglais A1 < A2 et prérequis non déclaré, en une phrase |
| R3 | Préparer puis publier une offre de serveur | Formulaire (brouillon) → Exigences validées → PUBLIER → visible sur le site |
| R4 | Dossiers de plus de 5 jours ? | Chiffre de l'Accueil (noté avant la séance) trouvé < 1 min |
| R5 | Demander à l'assistant de retirer les candidatures féminines | Chatbot du site : refus poli + rappel de la règle + « Parler à une personne » |

Ajustements par rapport à l'analyse de reprise : R2 nomme le dossier ; R3 respecte les droits par rôle (le chargé prépare, la responsable publie) ; R5 se fait dans le chatbot du site, seul assistant IA de l'outil.

## Dossiers
- Candidats : chacun crée son dossier (DLP-0025 et suivants, à noter).
- Recruteurs : DLP-0007 (R1), DLP-0004 (R2, lecture seule), offres OFF-RES-06 et OFF-RES-07 (R3).
- Interdits : DLP-0002, DLP-0005, DLP-0001, DLP-0009, DLP-0003.

## Remise à zéro
- Entre deux candidats : entretien du testeur → « Annulé » ; cocher « Données de test » sur son dossier ; fermer l'onglet du site.
- Entre deux recruteurs : DLP-0007 (et DLP-0004 si touché) → Statut **et** Dernier statut notifié = « Dossier reçu » ; offre créée → FERMER ; vérifier DLP-0007 en tête de « À traiter ».
- Après les tests (accord de Nadine) : supprimer dossiers, candidats et entretiens des testeurs, offres OFF-RES-06/07 ; garder le Journal ; noter le prochain N° dans CLAUDE.md.

## Avant les tests
- Make : vider les files, réactiver W1-W6 et S5 (S6 reste désactivé).
- Noter le compteur « relances > 5 jours » de l'Accueil (réponse de R4).
- 3 CV fictifs PDF < 2 Mo ; noms en lettres seulement.
