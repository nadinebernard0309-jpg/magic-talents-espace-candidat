# Étape 2 — Espace candidat (30/11, v2 le 01/12 en E03, mobilité en E03b)

Fichier unique : `espace-candidat/index.html`. HTML + CSS + JS, sans dépendance → GitHub puis Vercel (https://magic-talents.vercel.app/).
Portail **Magic Talents**, bandeau « Projet pédagogique fictif – The Bridge, sans lien avec The Walt Disney Company » permanent (dans l'en-tête collant), aucun logo ni image Disney. Charte graphique : voir CLAUDE.md (variables CSS en haut du `<style>` de `index.html`).
Référence des noms et des valeurs : `docs/dictionnaire-donnees.md`. **Airtable fait foi.**

## Écrans
| Adresse | Écran | Contenu |
|---|---|---|
| `#/` | Offres | Accroche, 3 offres ouvertes, filtre par famille, squelettes de chargement |
| `#/offre/OFF-ACC-01` | Détail | Missions, profil, étapes du recrutement, encadré **« À savoir avant de postuler »** (horaires et logement, E03b), récapitulatif (contrat, lieu, heures, réf.) + **« Ce que demande l'offre »** (exigences) |
| `#/postuler/OFF-ACC-01` | Candidature | Voir « Formulaire » ci-dessous |
| (après envoi) | Confirmation | N° de dossier en grand + bouton copier, prochaines étapes, lien « Suivre mon dossier » |
| `#/suivi` | Mon suivi | N° de dossier + e-mail → frise à 5 étapes → choix de créneau **seulement si « Entretien proposé »** |

## Formulaire (aligné sur W2, E03)
| Bloc | Champs | Règle |
|---|---|---|
| Vous | Prénom, nom, e-mail, téléphone, ville | Tous obligatoires ; ville seulement, jamais l'adresse |
| Disponibilités | 5 cases : Semaine · Week-ends · Soirées · Vacances scolaires · Juillet-août ; date de début possible (champ texte **JJ/MM/AAAA**, les « / » s'ajoutent tout seuls car le clavier chiffres d'Android n'en a pas ; converti en AAAA-MM-JJ pour Make) | Au moins 1 case ; date réelle et ≥ aujourd'hui. Pas de calendrier natif : il suivait la langue du navigateur (format américain sur un Chrome en anglais, voir `pannes.md`). L'aide rappelle ce que l'offre demande |
| Mobilité (E03b) | « Pouvez-vous vous rendre sur le site aux horaires indiqués ? » : Oui · Oui, si je trouve un logement · Je ne sais pas encore (boutons radio, juste après les cases de disponibilité), avec le rappel des horaires et du logement de l'offre | Obligatoire. Aide neutre : « Cette réponse aide l'équipe à préparer l'entretien ; elle ne change pas l'ordre de lecture de votre dossier. » Envoyée dans `mobilite` ; **jamais le filtre ni le score** (dictionnaire §8.2) |
| Langues | Français (A1→C2 + Langue maternelle), anglais (A1→C2), autres langues (facultatif, 120 car.) | Chaque niveau a une phrase simple pour se situer ; le niveau demandé par l'offre est rappelé |
| Prérequis | Case « Je remplis ce prérequis : … » | **Affichée seulement si l'offre a un prérequis** (OFF-RES-01). Jamais bloquante : le filtre signale, il ne refuse pas |
| Documents | CV en PDF (obligatoire), lettre en PDF (obligatoire seulement si l'offre l'exige), motivation 30–1 500 car. | **2 Mo au total** CV + lettre, contrôlé dès le choix du fichier ; un fichier renommé en .pdf est refusé (le contenu doit commencer par « %PDF ») |
| RGPD | Consentement (conservation 12 mois après la dernière candidature) | Obligatoire |

Retirés (dictionnaire §1) : « Expérience » (aucune colonne ne la recevait) et `offreIntitule` (Make relit l'intitulé dans Airtable). La source envoyée est `Portail web` (valeur exacte d'Airtable).
**Le candidat ne voit jamais** ni score de priorité, ni présélection, ni repère « Mobilité à aborder » (ni sur la confirmation, ni dans « Mon suivi »).
Phrase sous le formulaire : « Des règles visibles signalent ce qui manque ; une personne de l'équipe recrutement lit chaque dossier et décide. »

**Transport du CV (option A, dictionnaire §5)** : le navigateur lit le PDF et l'envoie en base64 dans le JSON (`cv: { nom, type, taille, contenu }`). Make le dépose avec « Upload an attachment ». Le CV n'est jamais publié en ligne. Délai d'attente de W2 : 20 s (12 s pour les autres services).

## Mon suivi : statuts et frise (E03)
Le site connaît **les 7 statuts exacts d'Airtable** (`STATUTS` en haut de la vue 5) et une frise à 5 étapes : Dossier reçu · CV en cours d'étude · Entretien proposé · Rendez-vous confirmé · Décision. L'étape vient du champ `etape` envoyé par Make (« Étape de suivi ») ; en démo, elle est déduite du statut.

| Statut | Frise | Message |
|---|---|---|
| Candidature envoyée | Étape 1 grisée « en cours d'enregistrement » | Enregistrement en cours |
| Dossier reçu | Étape 1 en cours | Pas d'action pour l'instant, ou **« Il manque : CV »** si le dossier est incomplet |
| CV en cours d'étude | Étape 2 | Pas d'action pour l'instant |
| Entretien proposé | Étape 3 | Choix du créneau |
| Rendez-vous confirmé | Étape 4 | Rendez-vous rappelé |
| Clôturé – Retenu | Tout coché, « Décision : candidature retenue » | Bonne nouvelle (vert) |
| Clôturé – Non retenu | Tout coché, « Décision : le processus est terminé » | Message neutre et bienveillant, **jamais en rouge** (badge gris) |

**Panne A1 (statut inconnu)** : si Make renvoie un statut absent de la liste (ex. « Clôturé - Non retenu » avec un tiret court), le site affiche « Nous n'arrivons pas à afficher l'avancement de votre dossier » au lieu d'une frise vide, et écrit `[Panne A1] Statut inconnu…` dans la console (F12). Correction : écrire le statut exact dans Airtable, ou l'ajouter à `STATUTS`.
Pour la montrer au jury : ouvrir la console sur « Mon suivi » et taper `afficherDossier({ numero:"DLP-0006", prenom:"Lucas", statut:"Clôturé - Non retenu" })`.

## États gérés
- Chargement : squelettes, boutons « Envoi en cours… » désactivés (pas de double envoi).
- Erreurs de saisie : message sous chaque champ, résumé en haut, focus sur le 1er champ à corriger. L'erreur disparaît dès que la saisie est corrigée.
- Erreurs du service : délai dépassé, réseau, HTTP, refus. La saisie **et les fichiers choisis** sont conservés, un bouton « Réessayer » s'affiche.
- Codes traduits en phrases : `INVALIDE`, `DOUBLON`, `OFFRE_FERMEE`, `FICHIER_TYPE`, `FICHIER_TROP_LOURD`, `CONSENTEMENT`, `INTROUVABLE`, `TROP_ESSAIS`, `NON_INVITE`, `CRENEAU_PRIS`.
- Dossier introuvable : même message si le numéro OU l'e-mail est faux, pour ne rien révéler.
- Brouillon : si on quitte le formulaire puis qu'on revient, les réponses, les cases et les fichiers sont remis.
- Anti-robot : champ piège invisible.
- Testé le 01/12 (E03, puis à nouveau en E03b) : mode démo, `?panne=1`, mobile 375 et 390 px (pas de défilement horizontal), navigation au clavier seul (ordre logique, contour visible).

## Modes (badge en pied de page)
- **Mode démo** : une URL de webhook vide → données locales recopiées d'Airtable (offres avec leurs exigences, 10 créneaux, DLP-0001 à DLP-0010 dans leur état de départ du 01/12). Les nouvelles candidatures (DLP-0011…) et les réservations sont gardées dans le navigateur (boîte `magicTalents.demo.v2` ; le contenu des PDF n'est pas gardé). Le bouton « Réinitialiser la démo » remet tout à zéro.
- **Connecté à Make** : coller les URLs dans `CONFIG.WEBHOOKS` en haut du script, service par service (le badge affiche « Make : 2/4 services connectés »).
- `?demo=1` force la démo (vidéo de secours) ; `?panne=1` simule une panne de Make.

## Contrat des webhooks
Version complète et à jour : **`docs/dictionnaire-donnees.md` §4** (W1 à W6). Résumé de ce que le site envoie :
- W1 `offres` : rien ; reçoit les offres avec `heures`, `salaire`, `horaires`, `logement` et `exigences`.
- W2 `candidature` : `offreId, offreRef, prenom, nom, email, telephone, ville, disponibilites[], mobilite, dateDebut, francais, anglais, autresLangues, prerequis, motivation, consentement, source: "Portail web", cv: {nom, type, taille, contenu}, lettre: {…} ou null` → `numeroDossier`.
- W3 `suivi` : `numeroDossier, email` → `dossier: { numero, prenom, intitule, statut, etape, rendezVous, creneaux, piecesManquantes }`.
- W4 `reservation` : `numeroDossier, email, creneauId` → `rendezVous`.

## Scénario de démo prêt
1. Offres → Serveur → Postuler (cases, question de mobilité, niveaux, case prérequis, CV PDF) → DLP-0011 affiché.
2. Mon suivi DLP-0011 → « Dossier reçu ».
3. Mon suivi DLP-0002 / karim.haddad@example.com → 3 créneaux → réserver → « Rendez-vous confirmé ».
4. Autres frises : DLP-0005 (CV en cours d'étude), DLP-0001 (Il manque : CV), DLP-0009 (enregistrement en cours = panne W2), DLP-0006 / DLP-0010 (décision).
5. Erreurs : mauvais e-mail (dossier introuvable), formulaire vide, fichier non PDF ou > 2 Mo, `?panne=1`, panne A1 dans la console.

## Reste à faire
- Page « Vos données » (RGPD), complément d'un dossier incomplet (W6) dans « Mon suivi ».
- Chatbot : emplacement `#chatbot-root` réservé.
- Branchement des webhooks Make (W1 à W4), puis test avec un vrai PDF de 2 Mo (E05).
