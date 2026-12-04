# Étape 2 — Espace candidat (30/11, v2 le 01/12 en E03, mobilité en E03b, formulaire en 3 étapes en E03c, complément du CV en E12b le 03/12)

Fichier unique : `espace-candidat/index.html`. HTML + CSS + JS, sans dépendance → GitHub puis Vercel (https://magic-talents.vercel.app/).
Portail **Magic Talents**, bandeau « Projet pédagogique fictif – The Bridge, sans lien avec Disneyland Paris » (04/12) permanent (dans l'en-tête collant), aucun logo ni image Disney. Charte graphique : voir CLAUDE.md (variables CSS en haut du `<style>` de `index.html`).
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

## Complément du CV dans Mon suivi (E12b, W6)
Un dossier « Incomplet » (CV manquant, `piecesManquantes: ["CV"]` dans W3) affiche, sous la frise, un encadré ambre :
- **« Il manque : CV »**, la date limite envoyée par W3 (`dateLimiteComplement`, texte « 08/12/2026 à 14:35 », heure de Paris) et la règle « sans mise à jour dans ce délai de 8 jours, la candidature est supprimée ». Si W3 n'envoie pas de date : « dans les 8 jours qui suivent votre candidature ».
- Un champ PDF (`#c-cv`) et le bouton **ENVOYER MON CV**. Contrôles **avant l'envoi**, comme le formulaire : fichier choisi, PDF, 2 Mo maximum, vrai PDF (début « JVBERi » en base64). Le message s'affiche sous le champ.
- **Rien d'autre** : ni présélection, ni motif, ni score (W3 ne les envoie pas). Pas d'encadré sur un dossier clôturé.
- Envoi : `{ action: "complement", numeroDossier, email, cv: {nom, type, taille, contenu} }` vers W6 (délai d'attente 20 s, comme W2).

| Réponse de W6 | Ce que voit le candidat |
|---|---|
| `ok: true` | « Merci, votre CV est bien reçu » en tête ; le dossier est relu (W3) : l'encadré disparaît, la frise est à jour |
| `RIEN_A_COMPLETER` | Dossier relu, avec « Votre dossier est déjà complet » (cas d'un 2ᵉ onglet ou d'un double envoi) |
| `DELAI_DEPASSE` | « Le délai de 8 jours est dépassé » + « Vous pouvez postuler à nouveau » + bouton VOIR LES OFFRES ; envoi désactivé (réessayer ne servirait à rien) |
| `FICHIER_TYPE` / `FICHIER_TROP_LOURD` | Message sous le champ et en encadré rouge (Make a revérifié le fichier) |
| `TROP_ESSAIS` | « Pour protéger les dossiers, les envois sont limités. Réessayez dans une heure. » |
| `INDISPONIBLE`, délai, réseau | « Service momentanément indisponible… Votre fichier reste sélectionné. » + bouton RÉESSAYER L'ENVOI |
| `INVALIDE` | « Envoi incomplet : choisissez de nouveau votre fichier PDF » |

Dans tous les cas d'échec, **le fichier choisi reste sélectionné** : le formulaire n'est pas redessiné.

Mode démo : DLP-0001 (Léa) a sa date limite d'Airtable (08/12/2026 à 14:35). Le dépôt réussit en local **jusqu'à cette heure**, puis la démo répond `DELAI_DEPASSE`, comme Make (mêmes contrôles, même ordre). Une candidature de démo sans CV reçoit une limite à J+8. Boîte de démo passée en `magicTalents.demo.v3` (la v2 n'avait pas la date limite).

Testé le 03/12 en local (`?demo=1`) : encadré et date, fichier .docx / PDF de 3 Mo / faux PDF refusés avant envoi, dépôt réussi au clavier seul (Tab → Entrée), `DELAI_DEPASSE` (envoi désactivé, fichier gardé), `RIEN_A_COMPLETER` (dossier relu), `?demo=1&panne=w6` (message de panne, fichier gardé, bouton « Réessayer l'envoi »), `?panne=1`, DLP-0002 sans encadré et réservation intacte, 390 px sans défilement horizontal, console sans erreur, badge « Connecté à Make · 5/5 » sans paramètre.

**Panne A1 (statut inconnu)** : si Make renvoie un statut absent de la liste (ex. « Clôturé - Non retenu » avec un tiret court), le site affiche « Nous n'arrivons pas à afficher l'avancement de votre dossier » au lieu d'une frise vide, et écrit `[Panne A1] Statut inconnu…` dans la console (F12). Correction : écrire le statut exact dans Airtable, ou l'ajouter à `STATUTS`.
Pour la montrer au jury : ouvrir la console sur « Mon suivi » et taper `afficherDossier({ numero:"DLP-0006", prenom:"Lucas", statut:"Clôturé - Non retenu" })`.

## États gérés
- Chargement : squelettes, boutons « Envoi en cours… » désactivés (pas de double envoi).
- Erreurs de saisie : message sous chaque champ, résumé en haut, focus sur le 1er champ à corriger. L'erreur disparaît dès que la saisie est corrigée.
- Erreurs du service : délai dépassé, réseau, HTTP, refus. La saisie **et les fichiers choisis** sont conservés, un bouton « Réessayer » s'affiche.
- Codes traduits en phrases : `INVALIDE`, `DOUBLON`, `OFFRE_FERMEE`, `FICHIER_TYPE`, `FICHIER_TROP_LOURD`, `CONSENTEMENT`, `INTROUVABLE`, `TROP_ESSAIS`, `NON_INVITE`, `CRENEAU_PRIS`, `RIEN_A_COMPLETER`, `DELAI_DEPASSE` (E12b).
- Scénario Make désactivé : Make répond « Accepted » (texte, pas du JSON) → le site affiche « Service momentanément indisponible » (code site `REPONSE`), jamais une page cassée (`pannes.md`, 03/12 E12b).
- Dossier introuvable : même message si le numéro OU l'e-mail est faux, pour ne rien révéler.
- Limite d'essais (E12) : 5 « Dossier introuvable » d'affilée → bouton « Voir mon dossier » bloqué 1 minute (compteur en mémoire, rien stocké). Détail : `securite.md` §4.
- Brouillon : si on quitte le formulaire puis qu'on revient, les réponses, les cases, le CV **et l'étape atteinte** sont remis.
- Anti-robot : champ piège invisible.
- Testé le 01/12 (E03, puis à nouveau en E03b) : mode démo, `?panne=1`, mobile 375 et 390 px (pas de défilement horizontal), navigation au clavier seul (ordre logique, contour visible).
- Testé le 01/12 (E03c) : parcours démo complet en 3 étapes jusqu'au n° de dossier puis « Dossier reçu » ; Continuer à vide (erreurs de l'étape seulement) ; Retour sans perte ; `?panne=w2` (message « Vos réponses sont conservées », CV et cases toujours là) ; `?panne=1` (offres en panne, inchangé) ; 390 px sans défilement horizontal ; clavier seul (Entrée = Continuer, focus sur le titre de l'étape). Une panne trouvée et corrigée (`pannes.md`, « Retour » à l'étape 1).

## Modes (badge en pied de page)
- **Mode démo** : une URL de webhook vide → données locales recopiées d'Airtable (offres avec leurs exigences, 10 créneaux, DLP-0001 à DLP-0010 dans leur état de départ du 01/12). Les nouvelles candidatures (DLP-0011…), les réservations et les compléments sont gardés dans le navigateur (boîte `magicTalents.demo.v3` depuis E12b ; le contenu des PDF n'est pas gardé). Le bouton « Réinitialiser la démo » remet tout à zéro.
- **Connecté à Make** (par défaut depuis E06, 02/12) : W1, W2, W3, W4 (E10) et **W6 (E12b)** branchés dans `CONFIG.WEBHOOKS` → badge **« Connecté à Make · 6/6 »** (W5 chatbot ajouté en E14). Filet de sécurité : si l'URL W4 ou W6 est vidée alors que W3 lit le vrai dossier, le site répond « pas encore ouverte » (W4) ou « indisponible » (W6) au lieu d'une fausse réussite de démo.
- **Démo sans CV** (E06) : comme Make, la démo crée un dossier « Incomplet » (`piecesManquantes: ["CV"]`) au lieu de refuser ; la confirmation affiche « Il manque : CV ». Le formulaire exige toujours le CV (cas réservé à la démo W6).
- `?demo=1` force la démo (vidéo de secours) ; `?panne=1` simule une panne de Make (les offres ne s'affichent plus) ; `?panne=w2` (E03c) ne met en panne **que l'envoi de la candidature** : on remplit le formulaire et on montre que la saisie est conservée. Les deux se combinent avec la démo : `?demo=1&panne=w2`. `?panne=w6` (E12b) ne met en panne **que l'envoi du complément** : « Mon suivi » s'affiche, l'envoi du CV échoue, le fichier reste sélectionné (`?demo=1&panne=w6` pour le faire sur DLP-0001 sans Make).

## Contrat des webhooks
Version complète et à jour : **`docs/dictionnaire-donnees.md` §4** (W1 à W6). Résumé de ce que le site envoie :
- W1 `offres` : rien ; reçoit les offres avec `heures`, `salaire`, `horaires`, `logement` et `exigences`.
- W2 `candidature` : `offreId, offreRef, prenom, nom, email, telephone, ville, disponibilites[], mobilite, dateDebut, francais, anglais, autresLangues, prerequis, motivation, consentement, source: "Portail web", cv: {nom, type, taille, contenu}` → `numeroDossier`, `piecesManquantes` (plus de `lettre` depuis E03c).
- W3 `suivi` : `numeroDossier, email` → `dossier: { numero, prenom, intitule, statut, etape, rendezVous, creneaux, piecesManquantes }`.
- W4 `reservation` : `numeroDossier, email, creneauId` → `rendezVous`.
- W3 renvoie aussi `dateLimiteComplement` (« 08/12/2026 à 14:35 », seulement si Incomplet ; ajouté le 03/12).
- W6 `complement` (E12b) : `numeroDossier, email, cv: {nom, type, taille, contenu}` → `numeroDossier`, `statut`.

## Scénario de démo prêt
1. Offres → Serveur → Postuler : étape 1 (Vous) → étape 2 (cases, mobilité, niveaux, case prérequis) → étape 3 (CV PDF, message) → DLP-0011 affiché.
2. Mon suivi DLP-0011 → « Dossier reçu ».
3. Mon suivi DLP-0002 / karim.haddad@example.com → 3 créneaux → réserver → « Rendez-vous confirmé » (avec `?demo=1` tant que W4 n'est pas branché).
4. Autres frises : DLP-0005 (CV en cours d'étude), DLP-0001 (Il manque : CV), DLP-0009 (enregistrement en cours = panne W2), DLP-0006 / DLP-0010 (décision).
5. Erreurs : mauvais e-mail (dossier introuvable), « Continuer » sur une étape vide, fichier non PDF ou > 2 Mo, `?panne=w2` (saisie conservée), `?panne=1`, panne A1 dans la console.

6. Complément (W6) : Mon suivi DLP-0001 / lea.moreau@example.com → « Il manque : CV » avant le 08/12/2026 à 14:35 → choisir un PDF → ENVOYER MON CV → « Merci, votre CV est bien reçu », encadré disparu. En réel : le dossier Incomplet créé le 07/12 au soir.

## Reste à faire
- **Chatbot (E14, 03/12)** dans `#chatbot-root` : bouton flottant « UNE QUESTION ? » → panneau (Échap ferme et rend le focus au bouton, fil `role="log"` + `aria-live`), mention « Assistant d'information : il ne prend aucune décision sur votre candidature », 3 questions suggérées, bouton « Parler à une personne » toujours visible, source sous chaque réponse. Appelle W5 avec l'offre affichée (`offreRef`) et les 4 derniers messages ; e-mail, téléphone et N° de dossier masqués avant l'envoi. **Mode simplifié** (FAQ embarquée `faq-chatbot.json` + règle `chatbot-mode-simplifie.js`, la même que dans Make) : en mode démo, avec `?panne=1`, si W5 ne répond pas en **15 s** (décision du 03/12 : l'IA met 5,5 à 9 s) ou répond une erreur. Un bandeau ambre le dit au candidat ; on y reste jusqu'au rechargement de la page.
  - **Q3 (04/12) – liens et téléphone** : sous chaque réponse, un bouton-lien choisi d'après la **source** (jamais d'après le texte de l'IA) : fiche d'offre → « VOIR L'OFFRE » (`#/offre/REF`), FAQ « Suivi de dossier » ou « Entretien » → « OUVRIR MON SUIVI » (`#/suivi`), FAQ « Données personnelles » → « VOS DONNÉES » (`#/donnees`). La catégorie est lue dans `faq-chatbot.json` (aussi pour les réponses IA, d'après le titre de la question). Un clic ferme le panneau ; la page ouverte prend le focus. Sous **600 px**, le panneau fait **60 % de la hauteur** (en-tête et bandeaux compactés) et un bouton **« RÉDUIRE » / « AGRANDIR »** le replie sur sa barre violette sans perdre la conversation. Testé en `?demo=1`, `?panne=1`, 390 px, clavier (Entrée sur les liens et sur Réduire) ; lien « Voir l'offre » vérifié avec une réponse IA simulée (sans appeler Make).
- Tester un vrai PDF proche de 2 Mo (W2 et W6).
