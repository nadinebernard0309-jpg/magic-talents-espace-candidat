# Étape 2 — Espace candidat (30/11, v2 le 01/12 en E03, mobilité en E03b, formulaire en 3 étapes en E03c)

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
| `#/donnees` | Vos données (E06) | Données demandées et pourquoi, ce qui n'est jamais demandé, « Comment votre dossier est lu » (règles humaines, score qui range sans refuser, aucune IA sur le CV, décision humaine, art. L1221-8), accord, 12 mois / Incomplet 8 jours, droits et à qui écrire. Lien dans le pied de page et sous la case de consentement (nouvel onglet : le formulaire reste ouvert). |

## Formulaire en 3 étapes (aligné sur W2 ; découpé en E03c)
« Environ 5 minutes, en 3 étapes » est annoncé en haut, au-dessus d'une barre de progression à 3 segments (fait = lavande, en cours = violet, à venir = gris).
| Étape | Contenu | Pourquoi |
|---|---|---|
| 1. Vous | Prénom, nom, e-mail, téléphone, ville | Le plus simple d'abord : le candidat s'engage sans effort |
| 2. Disponibilités, mobilité et langues | Disponibilités + date de début, question de mobilité, français, anglais, autres langues, case prérequis (si l'offre en a un) | Tout ce qui se compare aux exigences de l'offre est réuni |
| 3. CV et message de motivation | CV PDF, message (30 à 1 500 caractères, compteur), consentement | Le fichier et l'accord RGPD juste avant l'envoi |
- **Continuer** vérifie seulement les champs de l'étape (résumé en haut, focus sur le premier champ à corriger) ; **Retour** ne vérifie rien. Les 3 étapes restent dans la page (attribut `hidden`) : rien n'est effacé, le CV choisi reste choisi.
- **Un seul envoi à Make**, à l'étape 3, après une nouvelle vérification de tout le formulaire.
- Un seul bouton d'envoi (texte « Continuer » puis « Envoyer ma candidature ») : la touche Entrée fait la même chose que le bouton visible.
- Accessibilité : à chaque changement d'étape, le focus va sur le titre « Étape 2 sur 3 · … » (lu par le lecteur d'écran) ; l'étape en cours porte `aria-current="step"` dans la barre.
- *Phrase pour le jury : « le cours cite le formulaire trop long sans progression parmi les causes d'abandon ; je l'ai découpé sans rien changer à ce que reçoit Make ».*

| Bloc | Champs | Règle |
|---|---|---|
| Vous | Prénom, nom, e-mail, téléphone, ville | Tous obligatoires ; ville seulement, jamais l'adresse |
| Disponibilités | 5 cases : Semaine · Week-ends · Soirées · Vacances scolaires · Juillet-août ; date de début possible (champ texte **JJ/MM/AAAA**, les « / » s'ajoutent tout seuls car le clavier chiffres d'Android n'en a pas ; converti en AAAA-MM-JJ pour Make) | Au moins 1 case ; date réelle et ≥ aujourd'hui. Pas de calendrier natif : il suivait la langue du navigateur (format américain sur un Chrome en anglais, voir `pannes.md`). L'aide rappelle ce que l'offre demande |
| Mobilité (E03b) | « Pouvez-vous vous rendre sur le site aux horaires indiqués ? » : Oui · Oui, si je trouve un logement · Je ne sais pas encore (boutons radio, juste après les cases de disponibilité), avec le rappel des horaires et du logement de l'offre | Obligatoire. Aide neutre : « Cette réponse aide l'équipe à préparer l'entretien ; elle ne change pas l'ordre de lecture de votre dossier. » Envoyée dans `mobilite` ; **jamais le filtre ni le score** (dictionnaire §8.2) |
| Langues | Français (A1→C2 + Langue maternelle), anglais (A1→C2), autres langues (facultatif, 120 car.) | Chaque niveau a une phrase simple pour se situer ; le niveau demandé par l'offre est rappelé |
| Prérequis | Case « Je remplis ce prérequis : … » | **Affichée seulement si l'offre a un prérequis** (OFF-RES-01). Jamais bloquante : le filtre signale, il ne refuse pas |
| Documents | CV en PDF (obligatoire), message de motivation 30–1 500 car. avec compteur | **2 Mo pour le CV**, contrôlé dès le choix du fichier ; un fichier renommé en .pdf est refusé (le contenu doit commencer par « %PDF ») |
| RGPD | Consentement (conservation 12 mois après la dernière candidature) | Obligatoire |

Retirés (dictionnaire §1) : « Expérience » (aucune colonne ne la recevait) et `offreIntitule` (Make relit l'intitulé dans Airtable). **Lettre de motivation retirée en E03c** (dictionnaire §9, v1.4) : plus de champ dans le formulaire, plus de `lettreObligatoire` dans les offres, plus de `lettre` dans le JSON W2 ; le message court suffit. La source envoyée est `Portail web` (valeur exacte d'Airtable).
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
- Limite d'essais (E12) : 5 « Dossier introuvable » d'affilée → bouton « Voir mon dossier » bloqué 1 minute (compteur en mémoire, rien stocké). Détail : `securite.md` §4.
- Brouillon : si on quitte le formulaire puis qu'on revient, les réponses, les cases, le CV **et l'étape atteinte** sont remis.
- Anti-robot : champ piège invisible.
- Testé le 01/12 (E03, puis à nouveau en E03b) : mode démo, `?panne=1`, mobile 375 et 390 px (pas de défilement horizontal), navigation au clavier seul (ordre logique, contour visible).
- Testé le 01/12 (E03c) : parcours démo complet en 3 étapes jusqu'au n° de dossier puis « Dossier reçu » ; Continuer à vide (erreurs de l'étape seulement) ; Retour sans perte ; `?panne=w2` (message « Vos réponses sont conservées », CV et cases toujours là) ; `?panne=1` (offres en panne, inchangé) ; 390 px sans défilement horizontal ; clavier seul (Entrée = Continuer, focus sur le titre de l'étape). Une panne trouvée et corrigée (`pannes.md`, « Retour » à l'étape 1).

## Modes (badge en pied de page)
- **Mode démo** : une URL de webhook vide → données locales recopiées d'Airtable (offres avec leurs exigences, 10 créneaux, DLP-0001 à DLP-0010 dans leur état de départ du 01/12). Les nouvelles candidatures (DLP-0011…) et les réservations sont gardées dans le navigateur (boîte `magicTalents.demo.v2` ; le contenu des PDF n'est pas gardé). Le bouton « Réinitialiser la démo » remet tout à zéro.
- **Connecté à Make** (par défaut depuis E06, 02/12) : W1, W2, W3 branchés dans `CONFIG.WEBHOOKS` ; W4 vide → badge « Make : 3/4 services connectés ». Tant que W4 manque, « Réserver ce créneau » répond « La réservation en ligne n'est pas encore ouverte » (code site `RESERVATION_FERMEE`) : une réservation de démo afficherait « réservé » sans rien changer dans Airtable.
- **Démo sans CV** (E06) : comme Make, la démo crée un dossier « Incomplet » (`piecesManquantes: ["CV"]`) au lieu de refuser ; la confirmation affiche « Il manque : CV ». Le formulaire exige toujours le CV (cas réservé à la démo W6).
- `?demo=1` force la démo (vidéo de secours) ; `?panne=1` simule une panne de Make (les offres ne s'affichent plus) ; `?panne=w2` (E03c) ne met en panne **que l'envoi de la candidature** : on remplit le formulaire et on montre que la saisie est conservée. Les deux se combinent avec la démo : `?demo=1&panne=w2`.

## Contrat des webhooks
Version complète et à jour : **`docs/dictionnaire-donnees.md` §4** (W1 à W6). Résumé de ce que le site envoie :
- W1 `offres` : rien ; reçoit les offres avec `heures`, `salaire`, `horaires`, `logement` et `exigences`.
- W2 `candidature` : `offreId, offreRef, prenom, nom, email, telephone, ville, disponibilites[], mobilite, dateDebut, francais, anglais, autresLangues, prerequis, motivation, consentement, source: "Portail web", cv: {nom, type, taille, contenu}` → `numeroDossier`, `piecesManquantes` (plus de `lettre` depuis E03c).
- W3 `suivi` : `numeroDossier, email` → `dossier: { numero, prenom, intitule, statut, etape, rendezVous, creneaux, piecesManquantes }`.
- W4 `reservation` : `numeroDossier, email, creneauId` → `rendezVous`.

## Scénario de démo prêt
1. Offres → Serveur → Postuler : étape 1 (Vous) → étape 2 (cases, mobilité, niveaux, case prérequis) → étape 3 (CV PDF, message) → DLP-0011 affiché.
2. Mon suivi DLP-0011 → « Dossier reçu ».
3. Mon suivi DLP-0002 / karim.haddad@example.com → 3 créneaux → réserver → « Rendez-vous confirmé » (avec `?demo=1` tant que W4 n'est pas branché).
4. Autres frises : DLP-0005 (CV en cours d'étude), DLP-0001 (Il manque : CV), DLP-0009 (enregistrement en cours = panne W2), DLP-0006 / DLP-0010 (décision).
5. Erreurs : mauvais e-mail (dossier introuvable), « Continuer » sur une étape vide, fichier non PDF ou > 2 Mo, `?panne=w2` (saisie conservée), `?panne=1`, panne A1 dans la console.

## Reste à faire
- Complément d'un dossier incomplet (W6) dans « Mon suivi ».
- Chatbot : emplacement `#chatbot-root` réservé.
- Brancher W4 (réservation) quand le scénario Make existera ; tester avec un vrai PDF proche de 2 Mo.
