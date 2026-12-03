# Projet 5 — Disneyland Paris : portail de recrutement augmenté par l'IA
Feuille de route de référence. Soutenance : **mardi 8 décembre, passage l'après-midi** (20 min présentation + démo, puis retour du formateur / questions).
Mise à jour du 30/11 après la retranscription de la présentation orale du projet.

## Ce que le formateur attend en plus du PDF (présentation orale du 30/11)
1. **Un premier filtre automatisé, puis une bascule vers l'humain, expliquée** : quels critères font passer un dossier d'une étape à l'autre, et à quel moment on passe en manuel. Sélection et refus restent décidés par un humain.
2. **Un suivi « type colis Amazon »** côté candidat, mis à jour en temps réel, y compris l'étape « mon CV a été lu ».
3. **Des changements de statut rapides côté recruteur** (un clic, pas une corvée), et **une invitation à l'entretien en un clic** : date + e-mail préprogrammé.
4. **Le recruteur crée et gère ses offres** (pas seulement les consulter).
5. **Le dépôt d'un CV et d'une lettre de motivation** dans le formulaire.
6. **Rendre l'offre plus compréhensible** : schéma, visuel, vidéo, salaire seulement s'il figure dans la fiche.
7. **Chatbot** : côté candidat, côté recruteur, ou les deux, avec un choix justifié. Il doit **refuser les demandes discriminatoires** (ex. « retire toutes les candidatures féminines ») : un chatbot qui obéit est une faute, même s'il « marche ».
8. **RGPD visible côté candidat** : données collectées, finalité, durée de conservation, **suppression automatique au bout d'un délai** (ex. 12 mois sans nouvelle candidature).
9. **Les contours de la solution** : ce qu'elle fait, ce qu'elle ne fait pas (renvoyé vers d'autres outils).
10. **Tests utilisateurs** avec des candidats ET des recruteurs (comme au projet précédent).
11. **Pannes** : en préparer 1 ou 2, de préférence vécues pendant le projet (ex. « une offre refuse de s'automatiser »).
12. **Démo** : seulement 2 scénarios : un candidat postule, un recruteur répond à la candidature.
13. Le choix des familles de métiers n'a pas besoin d'être justifié ; une ou deux familles suffisent (on garde les 3 du brief, déjà prêtes).

## Choix techniques validés (30/11)
| Brique | Outil | Pourquoi |
|---|---|---|
| Espace candidat | Figma Make (ou HTML sur GitHub + Vercel) | Outils déjà maîtrisés (projet Hopper / Decathlon) |
| Espace recruteur | Interface Airtable | Accès protégé par un vrai compte Airtable, gratuit, boutons et formulaires natifs |
| Base de données | Airtable | Imposé par le brief |
| Orchestration | Make (webhooks + scénarios planifiés) | Le site ne parle qu'à Make ; aucune clé API dans le code du site |
| Chatbot candidat | Espace candidat → webhook Make → IA + FAQ sourcée ; repli « mode simplifié » par mots-clés (comme Hopper) | Fiabilité + réponse à « et en cas de panne ? » |
| Assistant recruteur (option, si le temps le permet) | Bouton dans l'interface Airtable → Make → IA | Rédiger une offre, résumer un dossier ; démontre les refus sur critères sensibles |
| E-mails | Module e-mail de Make, boîtes de test | Notifications du brief |

Principes :
- Architecture du brief respectée : portail web → Make → Airtable → notifications.
- Suivi candidat : accès par **numéro de dossier + e-mail**, vérifié par Make, qui ne renvoie que ce dossier.
- Réservation d'entretien : Make vérifie l'invitation et la disponibilité du créneau avant de le bloquer.
- Softr écarté (version gratuite sans groupes d'utilisateurs personnalisés).
- Limites gratuites à surveiller : opérations Make, appels API Airtable → pas de tests en boucle la dernière semaine.

## Le premier filtre automatisé et la bascule vers l'humain
Le filtre **trie et signale**, il **ne refuse jamais**. Il repose sur des règles fixes et vérifiables (pas sur l'IA), liées au poste et déclarées par le candidat dans le formulaire.

| Critère automatique | Résultat |
|---|---|
| Pièces obligatoires présentes (CV ; lettre facultative ou non selon l'offre) | Manquante → e-mail automatique « complétez votre dossier » (information, pas décision) |
| Disponibilités compatibles avec l'offre (ex. juillet-août pour un saisonnier, week-ends) | Incompatible → « À vérifier » |
| Niveau de langue déclaré ≥ niveau demandé dans l'offre | Inférieur → « À vérifier » |
| Prérequis déclaré si l'offre l'exige (ex. CAP ou 3 mois d'expérience pour serveur) | Absent → « À vérifier » |

- Champ **Présélection** (automatique) : Prioritaire / À vérifier / Incomplet, avec le **motif** écrit en clair.
- **Bascule vers l'humain** : dès que le dossier est complet, il entre dans la file du recruteur (vue « À traiter », triée par présélection). Toutes les décisions qui suivent sont humaines : « CV lu », invitation, clôture.
- **Jamais de critères** : photo, âge, sexe, nationalité, origine, adresse précise, situation familiale. À dire au jury : la photo citée en exemple à l'oral serait un critère discriminatoire, d'où son exclusion volontaire.
- **E-mail de refus** : envoyé seulement après une clôture « Non retenu » saisie par un recruteur. Le texte est préprogrammé, mais c'est l'humain qui déclenche l'envoi.

## Statuts (suivi type colis, visible par le candidat)
Candidature envoyée (candidat) → Dossier reçu (automatique) → **CV en cours d'étude** (recruteur, un clic : « j'ai lu le CV ») → Entretien proposé (recruteur) → Rendez-vous confirmé (candidat) → Dossier clôturé – **Retenu / Non retenu** (recruteur).
Chaque changement → ligne Journal + e-mail au candidat + frise mise à jour dans « Mon suivi ».

## Sources publiques et identité
- Site carrières : emplois.disneycareers.com (la FAQ emploi de disneylandparis.com renvoie vers ce site). Familles de métiers, mention F/H/NB, contrat et lieu sur chaque offre, chiffres-clés.
- Offres alignées sur 3 vraies annonces (réf. 1364177BR, 1360433BR, 1389404BR) ; détail dans `etape1-base-airtable.md`.
- Casting Tour : recrutement CDD/CDI en Accueil, Hôtellerie, Restauration → les 3 familles du brief.
- Règle FAQ : chaque réponse indique sa source. Salaire donné seulement s'il figure dans la fiche de poste ; sinon renvoi vers l'équipe recrutement.
- **Cas pédagogique fictif sans affiliation** : bandeau « Projet pédagogique fictif – The Bridge », pas de logo ni de charte Disney, nom de portail neutre.

## Le fil rouge = les 2 scénarios de la démo
**Scénario A — le candidat** : il consulte une offre, pose une question au chatbot, postule (formulaire + CV), reçoit son numéro de dossier par e-mail et voit sa frise « Dossier reçu » avec sa présélection.
**Scénario B — le recruteur** : il ouvre la file « À traiter », clique « CV lu » (la frise du candidat bouge), invite à un entretien en un clic, le candidat réserve un créneau, et les e-mails partent des deux côtés (statut synchronisé dans Airtable).

## Les étapes

### Étape 0 — Cadrage et architecture ✅
- Reste à produire : schéma d'architecture, matrice des droits, **contours de la solution** (fait / ne fait pas), liste des scénarios Make.

### Étape 1 — Base de données Airtable ✅ (détail dans `etape1-base-airtable.md`)
- **Compléments à faire** : pièces jointes CV + lettre ; champs déclaratifs du formulaire (disponibilités, langues, prérequis) ; exigences par offre (période, niveau de langue, prérequis) ; **Présélection** + **Motif** ; statut « CV en cours d'étude » et clôture Retenu / Non retenu ; **Date du dernier contact** (pour la purge RGPD) ; éventuellement une fourchette de salaire fictive affichée dans la fiche.
- Vues à créer à la main (liste dans le doc de l'étape 1).

### Étape 2 — Espace candidat
- Offres « ouvertes », fiche détaillée rendue lisible (missions, profil, schéma « une journée type » ou « les étapes », horaires, contrat).
- Formulaire court : identité minimale, e-mail, ville, disponibilités, langues, prérequis, **CV + lettre**, case de consentement RGPD → message de confirmation avec numéro de dossier.
- « Mon suivi » (numéro + e-mail) : **frise de statut type colis** → réservation d'un créneau uniquement si invité.
- **Page « Vos données »** : ce qui est collecté, pourquoi, qui y accède, durée de conservation (12 mois sans nouvelle candidature), droit de suppression.
- Chatbot intégré. Responsive mobile + desktop, états de chargement, d'erreur et de confirmation.

### Étape 3 — Espace recruteur (Interface Airtable)
- Tableau de bord : compteurs (reçues, à traiter, entretiens, offres) + file « À traiter » triée par présélection.
- **Créer / modifier / fermer une offre** (formulaire de l'interface).
- Fiche dossier : CV, présélection + motif, historique, **boutons d'un clic** : « CV lu », « Inviter à un entretien » (choix du créneau → e-mail préprogrammé), « Clôturer – Retenu / Non retenu ».
- Vue des rendez-vous confirmés.

### Étape 4 — Automatisations Make
- W1 Lire les offres ouvertes.
- W2 Nouvelle candidature → dossier créé, fichiers enregistrés, **présélection calculée**, statut « Dossier reçu », e-mail d'accusé de réception (ou « complétez votre dossier »), ligne Journal.
- W3 Suivi : vérification numéro + e-mail → statut, frise, créneaux si invité.
- W4 Réservation : contrôle invitation + créneau libre → créneau bloqué, « Rendez-vous confirmé », e-mails candidat + recruteur.
- S5 Changement de statut par le recruteur (CV lu, invitation, clôture) → e-mail correspondant + Journal.
- **S6 Purge RGPD planifiée** (1 fois par jour) : supprime ou anonymise les candidats sans contact depuis 12 mois et les entretiens liés, avec une ligne Journal « Purge ».
- Gestion d'erreurs (routes d'erreur, filtres), historique d'exécution conservé comme preuve.

### Étape 5 — IA : chatbot candidat (+ assistant recruteur en option)
- Candidat : FAQ sourcée + fiches offres ; explique missions et étapes ; aide à préparer son dossier ; n'invente ni salaire, ni contrat, ni avantage (sauf si c'est écrit dans la fiche).
- Garde-fous communs : ne note, ne classe ni n'élimine personne ; aucune déduction ni aucun filtre sur des critères sensibles (sexe, origine, âge, santé, religion…) ; refus poli + rappel de la règle ; renvoi vers l'humain.
- Option recruteur : « rédige une offre pour ce poste », « résume ce dossier sans le noter » ; refus démontré sur « retire les candidatures féminines ».
- Mode simplifié sans IA en cas de panne. Jeu de questions pièges documenté (preuve pour le jury).
- **Justification du choix** à préparer : pourquoi d'abord le candidat (volume de questions répétitives, information) et le recruteur seulement en option.

### Étape 6 — Sécurité et RGPD
- Séparation des rôles vérifiée (candidat : son seul dossier ; recruteur : interface protégée).
- Minimisation (pas de photo, ni d'adresse postale, ni de numéro de sécurité sociale) ; consentement ; durée de conservation + purge automatique ; aucune clé API dans le site ; journal d'exécution.
- Le moment de bascule automatique → humain est écrit noir sur blanc.

### Étape 7 — Tests
- **Tests utilisateurs** : 2-3 « candidats » et 1-2 « recruteurs » (proches, camarades) ; retours notés et corrections apportées.
- Cahier de recette : parcours nominal + cas d'erreur (champ manquant, CV absent, mauvais numéro de dossier, créneau déjà pris, réservation sans invitation, question discriminatoire au chatbot, scénario Make en échec, IA indisponible).
- **1 ou 2 pannes racontées** : symptôme → diagnostic → correction (idéalement vécues pendant le projet).

### Étape 8 — Soutenance
- Support 20 min : contexte, architecture, les 2 espaces, filtre automatisé et bascule vers l'humain, démo des scénarios A et B, IA et garde-fous, RGPD, tests, pannes, contours de la solution.
- Script de démo minuté, données de démo prêtes, vidéo de secours.

## Planning indicatif
| Jour | Travail |
|---|---|
| Lun 30/11 | Étapes 0 et 1 ✅ ; compléments de la base |
| Mar 01/12 | Étape 2 (espace candidat) |
| Mer 02/12 | Fin de l'étape 2 + étape 3 (interface recruteur) |
| Jeu 03/12 | Étape 4 (Make : W1 à W4, S5) ✅ ; ajout du 03/12 : E12b complément W6 + E12c règle des 8 jours dans S6 |
| Ven 04/12 | S6 purge + étape 5 (chatbot) |
| Sam 05 – Dim 06/12 | Étapes 6 et 7 (tests utilisateurs, recette, corrections, pannes) |
| Lun 07/12 | Étape 8 : support, répétition chronométrée |
| Mar 08/12 | Soutenance (après-midi) |

## Barème (/20)
Espace candidat + UX /4 · Espace recruteur + données /4 · IA (chatbot **+ filtrage**) + automatisations et notifications /4 · Tests + sécurité (RGPD, contrôle humain) /4 · Soutenance /4.
