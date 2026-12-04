# Scénarios Make – Magic Talents (Projet 5)

Version 12 – 04/12/2026 (E17 : R0 « Remise à zéro de la démo », §6 sexies). Version 11 – 04/12/2026 (Q6 : lien « Ouvrir le dossier » dans l'e-mail recruteur de W4, module 16). Version 10 – 04/12/2026 (Q4 : W5 lit la vue « Offres ouvertes » et donne une liste courte à l'IA, modules 18-19 ; sources vides retirées au module 15). Version 9 – 03/12/2026 (E13 : W5 Chatbot, agent IA + mode simplifié, §6 quinquies). Version 8 – 03/12/2026 (E12c : règle des 8 jours dans S6 + correction « vue vide »). Version 7 – 03/12/2026 (E12b : W6 Complément). Version 6 – 03/12/2026 (E12 : compteur d'essais TROP_ESSAIS dans W3 et W4). Version 5 – 02/12/2026 (E10 : W4 Réservation). Version 4 – 02/12/2026 (E09 : S5 Statuts, e-mails après un clic recruteur). Version 3 – 02/12/2026 (E07 : S6 Purge RGPD). Version 2 – 02/12/2026 (E05 : W2 Candidature). Version 1 – 02/12/2026 (E04 : W1 Offres et W3 Suivi). Référence du contrat : `dictionnaire-donnees.md` §4 et §5.
Le site ne parle **qu'à Make** ; Make est le seul à lire et écrire dans Airtable (`appCTd4S5kavBeZUu`). Aucune clé dans le site.

## 1. Où sont les choses dans Make

| Élément | Valeur | Pourquoi |
|---|---|---|
| Compte | Organisation « My Organization », équipe « My Team », zone **eu1** | Données hébergées en Europe (RGPD). |
| Dossier | **P5 – Magic Talents** (id 424219) | Le jury voit d'un coup d'œil les scénarios du projet, séparés des anciens exercices. |
| Connexion Airtable | « P5 – Airtable (base Projet 5 seulement) » **13574773**, créée par Nadine le 02/12 | Elle ne voit **que** la base Projet 5 (vérifié : 1 seule base visible) et n'a que les droits utiles. *Phrase jury : « même détourné, Make n'aurait accès à aucune autre base ».* |
| Connexion IA (E13) | « Make's AI Provider » **11702829** (fournisseur IA intégré à Make, la même que Hopper) | Aucune clé d'IA à gérer ni à cacher : Make facture en crédits. Modèle choisi : Claude Haiku 4.5. |
| Connexion Gmail | « Nadine's Gmail connection » **12778212** (boîte Gmail de Nadine), réautorisée par Nadine le 02/12 avec **toutes** les autorisations Gmail | Celle des projets précédents ; une seule connexion d'envoi pour tout le projet (W2, puis E09). |
| Structures de données | « P5 – W1 offre (une offre) » (736359) · « P5 – W3 réponse suivi » (736370) · « P5 – W5 réponse chatbot » (740524, E13) | Make fabrique le JSON lui-même : les guillemets et retours à la ligne des textes Airtable sont échappés sans risque. |
| Magasin de données (E12) | « P5 – Essais suivi » **282631** (structure « P5 – Essais suivi (compteur d'échecs) » 739830, 1 Mo) | Compte les échecs de W3, W4 et W6 par N° et par empreinte d'e-mail, à l'heure : 5 échecs → `TROP_ESSAIS`. À vider à la main avant la démo si on a fait des essais. |
| Scénario à la demande | « P5 – S5 Statuts (e-mails après un clic recruteur) » (8939862), **actif, planification « à la demande »** : il ne tourne que par « Exécuter une fois » | Le clic du recruteur est montré en direct, sans attendre une minute ni payer des passages à vide. |
| Scénario de répétition (E17) | « P5 – R0 Remise à zéro de la démo » (**8987348**), actif, planification « à la demande » : seulement « Exécuter une fois » | Remet la démo dans son état de départ avant chaque répétition, en 4 s, sans e-mail (§6 sexies). |
| Scénarios planifiés | « P5 – S6 Purge RGPD » (8928908), chaque jour à 03 h 17, **désactivé jusqu'après la soutenance** ; 2 parties depuis E12c : 12 mois sans contact, puis dossiers Incomplets 8 jours après la date limite | Pas de webhook : personne de l'extérieur ne peut déclencher une suppression. |
| Webhooks | « P5 – W1 Offres » (4214157) · « P5 – W2 Candidature » (4217491) · « P5 – W3 Suivi » (4214158) · « P5 – W4 Réservation » (4221796) · « P5 – W6 Complément » (4225592) · « P5 – W5 Chatbot » (4227655, E13) | Un webhook par service, comme dans le contrat : une panne sur l'un ne bloque pas l'autre. |

**URLs à coller dans `CONFIG.WEBHOOKS` (E06)** :
```js
offres:      "https://hook.eu1.make.com/u2bpq66n0dg8zcwfblb4ihxrn0f3tm54",  // W1
candidature: "https://hook.eu1.make.com/7gx3whboouw75ywrersihn4pej7luwto",  // W2
suivi:       "https://hook.eu1.make.com/6q8oovjk1dvkfitgc5eqqywrgdiuw1wp",  // W3
reservation: "https://hook.eu1.make.com/2acjg5x2i7vdujtjcfaa8qbls575eadl",  // W4 (E10)
complement:  "https://hook.eu1.make.com/igwapa86gdpdkufem877b6awfwjht005",  // W6 (E12b, à coller dans le site en E12b partie 2)
chatbot:     "https://hook.eu1.make.com/aopotdaqnk7et3h2499u6dk4t8uwofg5",  // W5 (E13, à coller dans le site en E14)
```

## 2. Plan Make et conséquences pour la démo

| Point | Valeur relevée le 02/12 | Ce que ça implique |
|---|---|---|
| Offre | **Core** (payante, mensuelle) | Pas les limites du plan gratuit. |
| Opérations | 10 000 / mois ; remise à zéro le **06/12 à 10 h 35** | Le compteur repart à 10 000 deux jours avant la soutenance. |
| Coût d'un appel | W1 ≈ 5 opérations ; W3 ≈ 13 (trouvé) ou 4 (introuvable) ; W2 ≈ 9 (refus) à 18 (dossier créé + e-mail) ; W4 = 8 (refus) ou 17 (réservation + 2 e-mails) | Une répétition complète de démo coûte moins de 100 opérations : aucun risque de panne de crédits. |
| Intervalle minimal de planification | **1 minute** | S5 et S6 peuvent tourner chaque minute pendant la démo ; « Exécuter une fois » reste le plus sûr devant le jury. |
| Webhooks | Déclenchement **immédiat** ; file d'attente 667 appels | Un scénario webhook actif ne consomme rien tant que personne ne l'appelle. |
| Priorité d'exécution | « low » | Mesuré 0,7 à 2,8 s (W1, W3) et **3 à 4,2 s pour W2** avec CV. Le site attend 12 s (20 s pour W2) : marge large. |
| Journal des webhooks | conservé 3 jours ; historique des exécutions 30 jours | Faire les captures d'écran pour la soutenance après le 05/12. |

## 3. W1 « P5 – W1 Offres » (scénario 8917069)

- **Déclencheur** : webhook « P5 – W1 Offres », immédiat. Le site envoie `{"action":"offres"}`.
- **Modules** :
  1. *Réception de la demande du site (W1)* – webhook.
  2. *Lire les offres ouvertes (vue Offres ouvertes)* – Airtable « Search records », table Offres, vue `viwxoLMdSEbWxhwGm`, tri par date de publication, 50 maximum. *Pourquoi la vue : c'est Airtable qui décide ce qui est « ouvert » ; Make ne recopie pas la règle.*
  3. *Mettre les offres au format du contrat* – « Aggregate to JSON » avec la structure « P5 – W1 offre ». `prerequis` est toujours `true`/`false` ; `salaire` vaut `null` si la fourchette est vide.
  4. *Répondre au site (liste des offres)* – « Webhook response », statut 200, en-têtes `Content-Type: application/json` et `Access-Control-Allow-Origin: *`.
- **Réponse** : `{ "ok": true, "offres": [ { id, ref, intitule, famille, contrat, lieu, heures, datePublication, resume, missions, profil, etapes, salaire, horaires, logement, exigences: { disponibilites, francais, anglais, prerequis, libellePrerequis } } ] }`. Champs internes jamais envoyés : Statut offre, Annonce réelle, Nb candidatures.
- **Route d'erreur** (sur le module 2) : *répondre INDISPONIBLE au site* → *écrire la ligne Erreur dans le Journal* → *arrêter proprement*.
  *Pourquoi répondre avant d'écrire : si Airtable est en panne, l'écriture du Journal échouera aussi ; le candidat reçoit quand même une réponse claire.*

## 4. W2 « P5 – W2 Candidature » (scénario 8927751)

- **Déclencheur** : webhook « P5 – W2 Candidature », immédiat. Le site envoie le JSON du dictionnaire §1 (W2) : `offreId, offreRef, prenom, nom, email, telephone, ville, disponibilites[], dateDebut, francais, anglais, autresLangues, prerequis, mobilite, motivation, consentement, source, cv: { nom, type, taille, contenu }`.

### 4.1 Principe : d'abord rassembler les faits, puis décider une seule fois

| N° | Module (nom affiché dans Make) | Ce qu'il fait | Pourquoi (phrase pour le jury) |
|---|---|---|---|
| 1 | Réception de la candidature envoyée par le site (W2) | Webhook. | Un webhook par service. |
| 2-3 | Chercher l'offre (ouverte, ID et référence cohérents) + Regrouper l'offre (0 ou 1) | Formule `AND(RECORD_ID()='…', {Statut offre}='Ouverte', {Référence}='…')`. | Make ne croit pas le site : il revérifie que l'offre existe, est ouverte et que l'ID correspond à la référence. |
| 4-5 | Chercher un dossier en cours (même e-mail) + Regrouper les offres déjà demandées | Dossiers du même e-mail **non clôturés et pas restés en « Candidature envoyée »**. | Un dossier bloqué par une panne (comme DLP-0009) ne doit pas empêcher le candidat de réessayer. |
| 6-7 | Chercher le candidat par e-mail + Regrouper le candidat (0 ou 1) | Retrouve la fiche Candidats existante. | Une personne = une fiche, même si elle postule à plusieurs offres. |
| 8 | Contrôler la candidature (une case par règle) | Variables `email` (minuscules), `idsOk`, `identiteOk`, `emailOk`, `declarationsOk`, `dateOk`, `motivationOk`, `sourceOk`, `consentementOk`, `cvPresent`, `cvPdf`, `cvTailleOk`, `offreOuverte`, `doublon`. | Chaque règle a son nom : dans l'historique d'exécution, on voit tout de suite laquelle a bloqué. |
| 9 | Décider : refus (avec son code) ou nouveau dossier | Un seul code, dans cet ordre : `INVALIDE` → `FICHIER_TYPE` → `FICHIER_TROP_LOURD` → `OFFRE_FERMEE` → `DOUBLON` → vide. | Une seule décision, lisible en une ligne ; le premier problème trouvé est celui qu'on annonce. |
| 10 | Refus ou nouveau dossier ? (routeur) | Route **Refus** → 11 *Répondre le code de refus*. Route **Nouveau dossier** → la suite. | Rien n'est écrit dans Airtable tant que tout n'est pas contrôlé. |

Règles de contrôle (module 8, revérifiées même si le site les fait déjà) :
- champs obligatoires présents ; prénom et nom ≤ 60, téléphone ≤ 20, ville ≤ 80, autres langues ≤ 120, motivation 30 à 1 500 caractères ;
- e-mail avec « @ » et « . », sans espace ni apostrophe ; ID et référence d'offre sans apostrophe (l'apostrophe est le seul caractère qui pourrait modifier une formule Airtable) ;
- valeurs de liste **exactes** d'Airtable (mobilité, français, anglais, disponibilités) : Make ne crée jamais de nouvelle valeur (« Smart links » désactivé) ;
- date de début au format `AAAA-MM-JJ`, aujourd'hui ou plus tard ; `source` = `Portail web` ; `consentement` = `true` (sinon `INVALIDE`, décision de Nadine du 02/12 ; le site affiche le même message que pour `CONSENTEMENT`) ;
- CV : s'il est envoyé, `application/pdf` **et** contenu qui commence par `JVBERi` (« %PDF »), et ≤ 2 796 204 caractères (= 2 Mo). *On mesure le fichier reçu, pas la taille annoncée par le navigateur.*
- **CV absent** : accepté → dossier « Incomplet » (complément possible 8 jours par W6). C'est ce qui permettra de créer le dossier Incomplet de démo du 07/12.

### 4.2 Création du dossier : un ordre pensé pour ne jamais laisser un dossier à moitié créé

| N° | Module | Ce qu'il fait |
|---|---|---|
| 12 | Créer ou mettre à jour le candidat (dernier contact = aujourd'hui) | « Upsert » : met à jour la fiche trouvée en 6, sinon la crée. Nom complet, prénom, nom, e-mail en minuscules, téléphone, ville, Consentement RGPD coché, **Date du dernier contact = aujourd'hui** (point de départ des 12 mois RGPD). |
| 13 | Créer la candidature (statut « Candidature envoyée ») | Offre, candidat, déclarations, **Mobilité déclarée**, Source « Portail web ». Pas de lettre (v1.4). |
| 14 | D'abord le CV, ensuite la suite du dossier (routeur) | Route 1 : 15 *Déposer le CV* (seulement si un CV est envoyé). Route 2 : la suite. Les routes s'exécutent dans l'ordre. |
| 15 | Déposer le CV dans le dossier (CV_DLP-XXXX.pdf) | « Upload an attachment » avec `toBinary(contenu; base64)`. Nom du fichier sans nom ni prénom. |
| 16 | Relire le dossier (formules de présélection et de score) | Lit les formules **après** le dépôt du CV. |
| 17 | Figer présélection et score, passer à « Dossier reçu » | Filtre « CV bien déposé (ou aucun CV envoyé) ». Copie en une seule écriture : Présélection (règles) → Présélection, Motif (règles) → Motif de présélection, Score (règles) → Score, Détail du score (règles) → Détail du score, Statut = **Dossier reçu**. |
| 18 | Répondre au site : numéro de dossier | `{ "ok": true, "numeroDossier": "DLP-0016", "piecesManquantes": [] }` (ou `["CV"]` si Incomplet). |
| 19 | Journal : « Candidature reçue » | Détail : N°, offre, source, CV déposé ou absent. |
| 20 | Journal : « Présélection calculée » | Détail : présélection, détail du score, motif. |
| 21 | E-mail d'accusé de réception (ou « une pièce manque ») | Gmail, sauf adresses `@example.com` (filtre). |
| 22 | Journal : « E-mail envoyé » | Détail : objet de l'e-mail. |

Pourquoi cet ordre (phrases pour le jury) :
- « Le dossier n'existe pour le recruteur qu'au statut Dossier reçu, et ce statut est écrit **en dernier**, en même temps que la présélection : soit tout est fait, soit le dossier reste visible dans la vue Panne W2. »
- « La présélection est copiée **après** le dépôt du CV : sinon la formule verrait "CV manquant" et figerait Incomplet pour toujours. »
- « Le site reçoit sa réponse dès que le dossier est complet ; le Journal et l'e-mail viennent après : une panne à ce moment-là ne bloque pas le candidat et ne crée pas de faux doublon. »

### 4.3 Pannes prévues (routes d'erreur)

| Où | Ce qui se passe | Ce que voit le candidat |
|---|---|---|
| Lecture Airtable (2, 4, 6), contrôles (8), candidat (12), candidature (13) | Réponse `INDISPONIBLE` + ligne Journal « Erreur » qui nomme l'étape. Avant 13 : rien n'est créé. | « Service momentanément indisponible… vos réponses sont conservées. » |
| **Dépôt du CV (15)** | Réponse `INDISPONIBLE` + ligne Journal « Erreur » **reliée au dossier** (« dépôt du CV impossible pour DLP-… ; dossier laissé au statut Candidature envoyée ») + **Commit** : tout le scénario s'arrête. Le dossier apparaît dans la vue **« Candidatures _ Panne W2 »** (`viw5Av5zjHlRPTLGw`). Filet de sécurité : le module 17 ne passe que si le CV est bien dans le dossier. | Même message ; il peut renvoyer sa candidature (le dossier bloqué ne compte pas comme doublon). |
| Relecture (16) ou copie de la présélection (17) | `INDISPONIBLE` + Journal « Erreur » relié au dossier ; dossier en « Candidature envoyée » → vue Panne W2. | Même message. |
| Journal 19, 20, 22 | Ignoré (la réponse est déjà partie). | Rien : son dossier est complet. |
| E-mail (21) | Ligne Journal « Erreur » « e-mail non envoyé pour DLP-… : … ». Le dossier reste complet. | Il a son numéro à l'écran ; l'équipe voit l'erreur au Journal. |

### 4.4 E-mails (Gmail, connexion 12778212)

| Cas | Objet | Contenu |
|---|---|---|
| Dossier complet | Magic Talents – Candidature DLP-XXXX bien reçue | « Bonjour {prénom}, nous avons bien reçu votre candidature au poste {intitulé}. » · N° de dossier · « Suivez votre dossier dans « Mon suivi » avec ce numéro et votre adresse e-mail. » |
| Incomplet | Candidature DLP-XXXX – une pièce manque | « … est enregistrée, mais il manque : CV (PDF, 2 Mo au total). » · N° · « Ajoutez-le dans « Mon suivi » avant le {date limite de complément} ; sans mise à jour sous 8 jours, la candidature sera supprimée. » |
| Les deux | | « **Aucune étape d'entretien n'est programmée à ce stade.** » (cours du 01/12) · lien `https://magic-talents.vercel.app/#/suivi?n=DLP-XXXX` · bandeau « Projet pédagogique fictif – The Bridge, sans lien avec The Walt Disney Company. » |

- **Adresses `@example.com`** : filtre « Adresse qui peut recevoir (pas @example.com) ». Ces adresses n'existent pas : Gmail recevrait un rejet. Les dossiers de démo (Karim, Inès…) ne déclenchent donc jamais d'envoi.
- **Comment tester un vrai envoi** : postuler avec la boîte de test de Nadine, alias « +p5test » (ou `+demo1`, `+demo2`…). Gmail ignore ce qui suit le « + » : tout arrive dans la boîte de Nadine, et chaque alias compte comme un **candidat différent** pour Make (pas de doublon entre deux alias).
- Pour la soutenance : utiliser un alias neuf (ex. `+jury1`) pour montrer l'e-mail en direct.

### 4.5 Réponses de W2

| Cas | Réponse |
|---|---|
| Dossier créé | `{"ok":true,"numeroDossier":"DLP-0016","piecesManquantes":[]}` |
| Dossier créé sans CV | `{"ok":true,"numeroDossier":"DLP-0017","piecesManquantes":["CV"]}` |
| Refus | `{"ok":false,"code":"INVALIDE" \| "FICHIER_TYPE" \| "FICHIER_TROP_LOURD" \| "OFFRE_FERMEE" \| "DOUBLON","message":"…"}` |
| Panne | `{"ok":false,"code":"INDISPONIBLE","message":"Candidature momentanément impossible"}` |

`piecesManquantes` est fabriqué avec `decodeURL("%5B%22CV%22%5D")` : c'est `["CV"]` écrit autrement, car Make ne permet pas d'écrire un guillemet dans un texte de formule.

## 5. W3 « P5 – W3 Suivi » (scénario 8917216)

- **Déclencheur** : webhook « P5 – W3 Suivi », immédiat. Le site envoie `{"action":"suivi","numeroDossier":"DLP-0002","email":"karim.haddad@example.com"}`.
- **Modules** :
  1. *Réception de la demande du site (W3)*.
  - **Ajout E12 (03/12) – compteur d'essais** : 30 *Compteur d'essais : clés de l'heure en cours* (N° et empreinte SHA-256 de l'e-mail) → 31-32 *Compteur : échecs de ce N° / de cet e-mail dans l'heure* (Data store « P5 – Essais suivi », 282631 ; en cas d'erreur : on laisse passer) → 33 *Trop d'essais ?* : route 34 **TROP_ESSAIS** (5 échecs ou plus, Airtable n'est pas interrogé) ; sinon, filtre « Moins de 5 échecs » puis la suite ci-dessous. Après « Répondre INTROUVABLE » : 35-36 *Compteur : +1 échec* (N° et e-mail). Détail et tests : `securite.md` §4.
  2. *Chercher le dossier (N° dossier ET e-mail)* – formule `AND({N° dossier}='DLP-0002', LOWER(ARRAYJOIN({E-mail candidat}))='karim.haddad@example.com')`. Make met le N° en majuscules et l'e-mail en minuscules, enlève les espaces et les apostrophes.
  3. *Regrouper le résultat (0 ou 1 dossier)*.
  4. *Dossier trouvé ou non ?* – route **Introuvable** → `INTROUVABLE` (même réponse si N° ou e-mail faux) ; route **Dossier trouvé** → prénom (6), offre (7), entretien confirmé (8-9), créneau du rendez-vous (10-11), créneaux libres si Peut réserver = Oui (12-13), réponse « Create JSON » (14), réponse (15).
- **Réponse si trouvé** : `{ "ok": true, "dossier": { numero, prenom, intitule, statut, etape, rendezVous, creneaux: [{ id, libelle, duree }], piecesManquantes } }`. Jamais envoyés : téléphone, ville, motivation, présélection, motif, score, mobilité, note interne, recruteur.
- **Routes d'erreur** : une sur chaque module qui lit Airtable (2, 6, 7, 8, 10, 12).

## 6. S6 « P5 – S6 Purge RGPD » (scénario 8928908)

- **Déclencheur** : planification **chaque jour à 03 h 17** (heure de Paris). *Pourquoi : la nuit, personne n'utilise le portail, donc aucune candidature (W2) ne s'écrit pendant qu'on supprime ; 17 plutôt que 00 pour éviter l'heure où tous les comptes Make se lancent en même temps.*
- **État au 02/12** : planification réglée mais **scénario désactivé jusqu'après la soutenance** (décision de Nadine du 02/12). *Pourquoi : activé, il supprimerait chaque nuit le candidat de test recréé pour la démo ; devant le jury, on clique « Exécuter une fois ».*
- **Ce qu'il lit** : partie 1, la vue « Candidats _ A purger » (`viwfNob1E1SsoCPL5`), filtre « À purger = Oui » (Date du dernier contact + 12 mois dépassée) ; partie 2 (E12c, §6.4), la vue « Candidatures _ Complément expiré » (`viwFFPE2oAtII2EsZ`). *Pourquoi la vue : c'est Airtable qui porte la règle, visible par tout le monde ; Make la revérifie.*
- **Structure depuis E12c** : module 1 → **aiguillage (routeur 19)** → branche 1 = partie 12 mois (modules 2 à 16, inchangés), branche 2 = partie 8 jours (modules 20 à 33). Make fait la branche 1 jusqu'au bout, puis la branche 2. *Pourquoi un aiguillage : quand une recherche ne trouve rien, Make arrête la suite ; mises bout à bout, une nuit sans candidat de 12 mois aurait empêché la purge des dossiers incomplets.*

### 6.1 Modules

| N° | Module (nom affiché dans Make) | Ce qu'il fait | Pourquoi (phrase pour le jury) |
|---|---|---|---|
| 1 | Démarrer la purge (date du jour) | Variable `jour` (JJ/MM/AAAA, heure de Paris). | Une seule date pour toute la ligne Journal. |
| 2 | Lire les candidats à purger (vue Candidats _ A purger, 50 maximum) | Airtable « Search records », tri du plus ancien dernier contact, **50 au maximum**. | **Garde-fou n° 2** : si la vue se trompait et renvoyait toute la base, on ne pourrait pas tout effacer d'un coup ; le reste attend le passage suivant. |
| 3 | Garde-fou : Make recalcule « dernier contact il y a plus de 12 mois » | Variable `plusDe12Mois` = date du dernier contact + 12 mois **avant aujourd'hui** (même règle que la formule Airtable) ; `false` si la date est vide. **Filtre ajouté le 03/12 (E12c)** : « une fiche a vraiment été trouvée » (voir `pannes.md`, fausse alerte quand la vue est vide). | **Garde-fou n° 1** : Make ne croit pas la vue sur parole, il refait le calcul lui-même. |
| 4 | Purger ou bloquer ? (routeur) | Route **bloquer** → 5 ; route **purger** → 6 à 15. | Chaque candidat passe par une seule des deux routes. |
| 5 | Garde-fou : signaler au Journal sans supprimer | Ligne « Erreur » : « la vue contient une fiche de moins de 12 mois… elle n'a PAS été supprimée. Fiche : rec… » (identifiant technique seulement). | Une anomalie de la vue se voit au Journal, sans perte de données. |
| 6 | Lire ses candidatures (pour trouver ses entretiens) | Formule `OR(RECORD_ID()='rec…', …)` à partir du lien « Candidatures » de la fiche. | On suit les liens de la base, pas l'e-mail : on ne touche qu'aux dossiers de cette personne. |
| 7 | Regrouper ses candidatures (0, 1 ou plusieurs) | Agrégateur : id + entretiens de chaque dossier. | Même sans dossier, la suite continue (cas du candidat de test d'origine). |
| 8-10 | Pour chaque entretien → **1) Supprimer l'entretien (le créneau redevient Libre)** → compter | Suppression dans Entretiens. | Le créneau est « Libre » dès qu'aucun entretien confirmé n'y est rattaché (formule « Disponibilité ») : supprimer l'entretien suffit, Make n'a rien à écrire dans Créneaux. |
| 11-13 | Pour chaque candidature → **2) Supprimer la candidature (avec son CV et sa lettre)** → compter | Suppression dans Candidatures. | Les fichiers sont des pièces jointes de la ligne : ils disparaissent avec elle. |
| 14 | **3) Supprimer le candidat (en dernier)** | Suppression dans Candidats. | Toujours du « plus petit » au « plus grand » : en cas de panne, on ne laisse jamais un dossier sans son candidat. |
| 15 | Compter les candidats purgés (sans nom ni e-mail) | Agrégateur : pour chaque candidat, nombre de dossiers et d'entretiens. | On ne garde que des nombres. |
| 16 | Journal : « Purge RGPD » (date et nombres, anonyme) | Seulement s'il y a au moins 1 candidat purgé. Détail : « Purge RGPD du 02/12/2026 : 1 candidat(s) supprimé(s) (dernier contact il y a plus de 12 mois), avec 1 dossier(s) (CV compris) et 1 entretien(s) ; créneaux libérés. Aucun nom ni e-mail conservé. » (+ « Limite de 50 atteinte… » si besoin). Champ Candidature **vide**. | Le Journal prouve que la purge a eu lieu sans recréer les données qu'on vient d'effacer. Une nuit sans rien à purger n'écrit rien : l'historique Make suffit. |

### 6.2 Pannes prévues (routes d'erreur)

| Où | Ce qui se passe |
|---|---|
| Lecture de la vue (2) | Ligne Journal « Erreur » (« Rien n'a été supprimé ») + **Commit** : arrêt de toute la purge. |
| Lecture des candidatures (6), suppression d'un entretien (9), d'une candidature (12), d'un candidat (14) | Ligne Journal « Erreur » qui dit ce qui **n'a pas** été supprimé + **Commit** : tout s'arrête. Le candidat reste dans la vue : il sera repris la nuit suivante. *Phrase jury : « au premier problème, on s'arrête ; on ne supprime jamais un candidat dont les dossiers n'ont pas pu être effacés ».* |
| Écriture du Journal (5, 16) | Ignorée : la purge est faite, l'historique Make en garde la trace. |

Toutes les lignes « Erreur » de S6 commencent par « S6 Purge RGPD – » et ne contiennent ni nom ni e-mail.

### 6.3 Test du 02/12 (accord de Nadine : « test complet »)

| Étape | Constat |
|---|---|
| Préparation | Au candidat « Test Purge RGPD » (test.purge@example.com, dernier contact 15/10/2025, À purger = Oui), ajout d'un dossier fictif **DLP-0017** (OFF-HOT-01, « Rendez-vous confirmé », CV PDF, Données de test cochée) et d'un **entretien n° 3** « Confirmé » sur le créneau HOT **11/12/2026 à 10:00 – Visio**. |
| Avant | Candidat présent dans la vue (1 fiche) ; DLP-0017 avec son CV ; créneau du 11/12 « **Réservé** » (1 réservation confirmée). |
| Exécution | « Exécuter » via Make le 02/12 à 09 h 16 : **Succès**, 2,3 s, **14 opérations**, exécution `8ff9bbb3bea94464a5e187377259a7d3` (historique gardé 30 jours, jusqu'au 01/01/2027). Scénario réactivé seulement le temps du test, puis désactivé. |
| Après | Candidat, DLP-0017 (et son CV), entretien n° 3 supprimés ; vue « Candidats _ A purger » vide ; créneau du 11/12 redevenu « **Libre** » ; les 10 candidats de démo intacts (À purger = Non) ; entretiens 1 et 2 (DLP-0003, DLP-0008) intacts. |
| Journal | Ligne **32** « Purge RGPD », Acteur « Make (automatique) », texte ci-dessus, aucun lien vers un dossier. |
| Remise en état | Candidat « Test Purge RGPD » recréé à l'identique (Prénom « Test », Nom « Purge RGPD », test.purge@example.com, Consentement et Données de test cochés, dernier contact 15/10/2025 → À purger = Oui), **sans dossier**. Prochain dossier réel : **DLP-0018** (DLP-0017 a été consommé par le test). |
| Coût | Démo de S6 ≈ 6 opérations (candidat seul) à 14 (avec dossier et entretien). |

**Pour la démo** : montrer la vue « Candidats _ A purger » (1 fiche) → Make, S6, « Exécuter une fois » → vue vide → Journal « Purge RGPD ». Puis recréer le candidat de test (ou demander à Claude) pour la répétition suivante.

### 6.4 Partie 2 (E12c) : dossier « Incomplet » 8 jours après la date limite

Règle annoncée au candidat (e-mail Incomplet, page « Vos données ») : sans CV dans les 8 jours, la candidature est supprimée. Ce n'est pas une décision sur le profil, c'est le nettoyage d'un dossier jamais terminé.

| N° | Module (nom affiché dans Make) | Ce qu'il fait | Pourquoi (phrase pour le jury) |
|---|---|---|---|
| 1 | Démarrer la purge (date du jour, réglage de test à 0) | Ajout de la variable `decalageTestJours` = **0**. | Réglage de test seulement (voir §6.5). S'il n'est pas à 0, chaque ligne du Journal porte « [TEST : délai avancé de N jour(s)] » : impossible de l'oublier sans le voir. |
| 20 | Partie 2 – Lire les dossiers incomplets expirés (vue Complément expiré, 50 maximum) | Vue `viwFFPE2oAtII2EsZ` : Présélection = Incomplet ET Date limite **avant aujourd'hui** (donc un dossier n'y entre que le **lendemain** de sa limite). Tri date limite croissante, 50 maximum. | Même garde-fou n° 2 que la partie 1 : jamais plus de 50 suppressions par nuit. |
| 21 | Garde-fous : Make revérifie Incomplet, pas de CV, date limite dépassée | Filtre « un dossier a vraiment été trouvé », puis 3 variables : `preselection`, `nbCV` (nombre de fichiers CV), `delaiDepasse` (date limite < maintenant, heure de Paris, à la minute). | Make ne croit pas la vue sur parole : il refait les 3 contrôles lui-même. |
| 22 | Purger ou bloquer ? (8 jours) | Route **bloquer** si **une seule** règle n'est pas confirmée → 23 ; route **purger** si les **trois** sont confirmées → 24. | Une seule route possible par dossier. |
| 23 | Garde-fou : signaler au Journal sans supprimer | Ligne « Erreur » : « le dossier DLP-… est dans la vue mais Make ne confirme pas la règle (Présélection ; CV ; date limite dépassée). Il n'a PAS été supprimé. » Reliée au dossier (qui existe encore). | Une anomalie de la vue se voit au Journal, sans perte de données. |
| 24-26 | Pour chaque entretien du dossier → **1) Supprimer l'entretien** → compter | Souvent aucun (un dossier sans CV n'est normalement pas invité). | Toujours du plus petit au plus grand, comme la partie 1. |
| 27 | **2) Supprimer la candidature (et ses pièces jointes)** | Suppression dans Candidatures. | Les fichiers sont des pièces jointes de la ligne : ils disparaissent avec elle. |
| 28-29 | Relire la fiche candidat + compter ses autres candidatures | Recherche par identifiant technique (lien « Candidat »), puis nombre de candidatures restantes. | On relit **après** la suppression : la base dit elle-même s'il reste un autre dossier. |
| 30-31 | Supprimer le candidat ou le garder ? → **3) Supprimer le candidat** | Seulement si la fiche n'a **plus aucune** candidature. | Une personne qui a postulé ailleurs garde sa fiche pour son autre dossier (ses 12 mois continuent). |
| 32 / 33 | Journal « Purge RGPD » (une ligne **par dossier**) | « Purge RGPD (dossier incomplet) du JJ/MM/AAAA : dossier DLP-… supprimé (CV jamais reçu, date limite de complément dépassée : …), avec N entretien(s) ; fiche candidat supprimée (aucune autre candidature) » ou « … conservée (N autre(s) candidature(s) en cours) ». « Aucun nom ni e-mail conservé. » Champ Candidature vide. | Le N° de dossier permet de répondre « oui, votre dossier a été supprimé le … » sans garder de donnée personnelle. |

**Routes d'erreur (partie 2)** : lecture de la vue (20) → Erreur « Rien n'a été supprimé » + arrêt ; suppression d'un entretien (25) → Erreur « ni le dossier ni le candidat n'ont été supprimés » + arrêt ; suppression du dossier (27) → Erreur « le candidat n'a pas été supprimé » + arrêt ; relecture (28) ou suppression (31) du candidat → Erreur « dossier supprimé, fiche à vérifier à la main » + arrêt. Écriture du Journal (23, 32, 33) → ignorée. Toutes les lignes commencent par « S6 Purge RGPD (8 jours) – » et contiennent le N° de dossier, jamais de nom ni d'e-mail.

**Ordre des contrôles** : vue (Airtable) → 3 garde-fous (Make) → suppression. *Phrase jury : « Le filtre ne refuse jamais. Un dossier jamais complété est supprimé, comme annoncé au candidat ; et Make vérifie trois fois avant d'effacer quoi que ce soit. »*

### 6.5 Test du 03/12 (E12c, accord de Nadine : « test complet »)

Méthode : DLP-0001 n'est jamais touché. La date limite est une formule (date de candidature + 8 jours) : on ne peut pas créer un dossier « déjà expiré ». Deux réglages temporaires, annulés à la fin : la vue « Complément expiré » montre aussi les dossiers de test (`OU N° dossier = DLP-0022 / DLP-0023`) et `decalageTestJours` passe à 9 pour l'exécution 2.

| Étape | Constat |
|---|---|
| Préparation (12 h 26-12 h 28) | Candidat **A** « Test Huit-Jours A » (test.huitjours.a@example.com) : **DLP-0022** Incomplet sans CV + **entretien n° 8 « Annulé »** (créneau 10/12 11:00, reste Libre). Candidat **B** « Test Huit-Jours B » : **DLP-0023** Incomplet sans CV + **DLP-0024** « À vérifier » (autre candidature, hors vue). Limites : 11/12/2026 13 h 26-13 h 27. « Test Purge RGPD » : dernier contact mis à aujourd'hui pour que la partie 1 ne le supprime pas. Journal avant : dernière ligne **71**. |
| Exécution 1 (réglage 0) | 12 h 27, **Succès**, 2,2 s, **10 opérations**, exécution `cc84dfbe2d6d40aa9e60e3ef21b42f36`. Garde-fou : lignes **73** et **74** « Erreur » (DLP-0022 et DLP-0023 : « date limite dépassée : false ») ; **rien supprimé**. A révélé la fausse alerte de la partie 1 (ligne **72**, « Fiche : » vide) → corrigée (`pannes.md`). |
| Exécution 2 (réglage 9) | 12 h 29, **Succès**, 3,8 s, **20 opérations**, exécution `f1ff522223554f278d88ea41adc7327b` (historique jusqu'au 02/01/2027). Ligne **75** « Purge RGPD » : DLP-0022 supprimé, 1 entretien, fiche candidat supprimée. Ligne **76** : DLP-0023 supprimé, 0 entretien, fiche conservée (1 autre candidature). Plus de fausse alerte de la partie 1. |
| Après | A, DLP-0022 et l'entretien n° 8 n'existent plus ; B et DLP-0024 présents ; **DLP-0001 intact** (Incomplet, limite 08/12 14 h 35) ; entretiens 1, 2, 6, 7 intacts. |
| Remise en état (12 h 30-12 h 31) | Vue remise à son filtre d'origine ; « Test Purge RGPD » remis au 15/10/2025 (À purger = Oui) ; DLP-0024 puis la fiche B supprimés (accord de Nadine) ; `decalageTestJours` = 0 ; **S6 désactivé**. Il reste les 10 dossiers de démo. **Prochain dossier réel : DLP-0025.** |

### 6.6 DLP-0001 et la soutenance du 08/12

- **Protection** : DLP-0001 a sa limite le 08/12 à 14 h 35 ; la vue (« avant aujourd'hui ») ne le montre **qu'à partir du 09/12**. Même si S6 tournait le 08/12, Make ne le lirait pas. Et avant 14 h 35, le garde-fou de Make refuserait de toute façon. Avec **S6 désactivé** et seulement « Exécuter une fois » pendant la démo, il ne peut pas être supprimé avant la démo. Pas de protection supplémentaire nécessaire. **Ne pas modifier le filtre de la vue avant la soutenance.**
- **À montrer le 08/12** : (1) la fiche DLP-0001 et sa limite ; (2) la vue « Complément expiré » vide : « il n'y apparaîtra que demain » ; (3) si la démo a lieu après 14 h 35, un complément sur DLP-0001 depuis « Mon suivi » → `DELAI_DEPASSE` (W6, sans rien écrire) ; (4) S6 « Exécuter une fois » : la partie 2 lit la vue, ne trouve rien, ne supprime rien ; (5) la preuve du test : exécution `f1ff5222…` dans l'historique Make et lignes 73 à 76 du Journal.

## 6 bis. S5 « P5 – S5 Statuts (e-mails après un clic recruteur) » (scénario 8939862) — E09

### 6 bis.1 Choix de la méthode (décision du 02/12)

| Méthode | Pour | Contre |
|---|---|---|
| (a) Automatisation Airtable native « Statut change → e-mail + Journal » | Immédiate, rien à cliquer | La base est sur le plan gratuit d'Airtable (100 exécutions d'automatisation par mois) ; e-mail envoyé par Airtable (pas par la boîte Gmail de W2) ; aucun compte Gmail relié à Airtable ; une 2ᵉ « usine à e-mails » à expliquer à côté de Make |
| (b) Scénario Make « P5 – S5 Statuts », lancé à la main ou planifié | Même outil, même Gmail, même filtre @example.com et même Journal que W2 ; Make est en offre **Core** (pas gratuite) : planification possible **toutes les minutes**, 10 000 opérations par mois | Pas instantané : 1 clic sur « Exécuter une fois », ou jusqu'à 1 minute d'attente si planifié |
| (c) Automatisation Airtable qui appelle un webhook Make (instantané) | Immédiat **et** e-mails dans Make | Airtable n'a pas d'action « appeler un webhook » : il faut un script, et donc un maillon de plus qui peut casser pendant la démo |

**Choix : (b).** *Phrase pour le jury : « tous les e-mails partent du même endroit, Make, avec la même boîte Gmail et le même Journal ; Make ne décide rien, il constate le clic du recruteur et prévient le candidat. »*
Réglage pour la démo : « Exécuter une fois » juste après le clic (résultat en 3 secondes). *Pourquoi pas toutes les minutes en permanence : un passage à vide coûte 4 opérations, soit environ 5 800 par jour.*

### 6 bis.2 Comment Make sait qu'un recruteur a cliqué

Nouveau champ **« Dernier statut notifié »** (table Candidatures, texte, `fldg8YGObr8xTqxRn`), écrit **seulement par Make**.
- Statut ≠ Dernier statut notifié → un humain a changé le statut et Make ne l'a pas encore traité.
- Dernier statut notifié = l'**ancien statut** écrit au Journal.
- Make note le nouveau statut **avant** d'envoyer l'e-mail : un 2ᵉ passage ne renvoie jamais le même e-mail (vérifié : 3ᵉ exécution du test = 0 envoi).
- Initialisé le 02/12 avec le statut actuel des 10 dossiers : aucun e-mail n'est parti au premier passage.
- Autre champ ajouté : **« Prénom candidat »** (recherche dans Candidats, `flduRWSHBeHaMsiBw`) pour « Bonjour Chloé ».

### 6 bis.3 Modules

| N° | Module (nom affiché dans Make) | Ce qu'il fait | Pourquoi (phrase pour le jury) |
|---|---|---|---|
| 1 | Réglage : boîte de test | `boiteTest` = boîte de test de Nadine (alias « +p5test ») | Une seule ligne à changer pour la boîte de démo. |
| 2 | Chercher les dossiers dont le statut a changé | Formule : `AND({Statut}!=BLANK(), {Statut}!={Dernier statut notifié}, NOT(AND({Statut}='Clôturé – Non retenu', {Motif de refus communiqué}=BLANK())))`, 20 maximum | Un **Non retenu sans motif** n'est pas pris : aucun refus ne part tant qu'un humain n'a pas choisi le motif (la fiche affiche « ⚠ Choisir le motif de refus communiqué »). Dès que le motif est choisi, l'e-mail part au passage suivant. |
| 3 | Préparer le message | Variables : numéro, ancien, nouveau, `demo` (adresse en @example.com ?), destinataire, prénom, intitulé, événement, objet, phrase du motif | Tout est calculé une fois, puis réutilisé : l'objet du Journal est le même que celui de l'e-mail. |
| 4 | Statut qui demande un e-mail ? (routeur) | Route 1 : CV en cours d'étude, Entretien proposé, Clôturé – Retenu, Clôturé – Non retenu. Route 2 : les autres. | |
| 5 | 1) Noter le statut comme traité | Dernier statut notifié = nouveau statut | Anti-doublon : écrit **avant** l'envoi. |
| 6 | 2) Journal : la décision du recruteur | Événement `CV lu` / `Invitation envoyée` / `Clôture – Retenu` / `Clôture – Non retenu`, **Acteur = Recruteur**, Ancien statut, Nouveau statut, lien au dossier | Le Journal montre que la décision vient d'un humain. |
| 7 | 3) E-mail au candidat | Gmail (connexion 12778212). Adresse en `@example.com` → **boîte de test**, objet préfixé « [Démo] » et avertissement en tête, qui donne **l'adresse du dossier à utiliser dans « Mon suivi »** (ex. chloe.garcia@example.com ; ajout du 02/12, demande de Nadine) | Les dossiers de démo sont fictifs : sans redirection, aucun e-mail ne serait visible devant le jury. Aucun envoi vers une adresse inexistante. |
| 8 | 4) Journal : « E-mail envoyé » | Acteur Make (automatique), ancien et nouveau statut, objet, « envoyé au candidat » ou « à la boîte de test » | Aucune adresse e-mail écrite au Journal (minimisation). |
| 9-10 | Route 2 : noter le statut ; Journal « Statut modifié » | Sans e-mail. Journal seulement s'il y avait un ancien statut (pas pour un dossier tout juste créé par W2). Acteur « Candidat » pour Rendez-vous confirmé, sinon « Recruteur ». | Un retour en arrière (ex. « Dossier reçu ») laisse une trace. |

### 6 bis.4 Les e-mails (matrice du dictionnaire §2 et §9)

| Statut | Objet | Contenu |
|---|---|---|
| CV en cours d'étude | Votre CV est entre les mains de l'équipe | « Une personne de l'équipe recrutement vient de lire votre CV pour le poste … » · « Vous recevrez une réponse par e-mail ; vous pouvez suivre l'avancement dans « Mon suivi ». » |
| Entretien proposé | Invitation à un entretien – {intitulé} | « Nous souhaitons vous rencontrer pour le poste … » · « Choisissez votre créneau dans « Mon suivi »… les places sont limitées. » · **« Cette invitation n'implique pas une décision d'embauche. »** · bouton « Choisir mon créneau dans Mon suivi » → `https://magic-talents.vercel.app/#/suivi?n=DLP-XXXX` |
| Clôturé – Retenu | Bonne nouvelle pour votre candidature | « Votre candidature au poste … est retenue. » · « L'équipe vous contacte sous peu pour la suite (contrat, date d'arrivée). » |
| Clôturé – Non retenu (seulement avec un motif choisi) | Réponse à votre candidature – {intitulé} | « Nous ne pouvons pas donner une suite favorable à votre candidature au poste … cette fois-ci. » · **phrase liée au motif** (§9 ; rien pour « Sans motif communiqué ») · « Merci pour le temps que vous avez consacré à votre candidature. **Nos autres offres restent ouvertes à votre candidature.** » · « Vos données sont conservées 12 mois puis supprimées ; vous pouvez demander leur suppression avant. » |
| Tous | | N° de dossier, lien vers Mon suivi, signature, bandeau « Projet pédagogique fictif – The Bridge, sans lien avec The Walt Disney Company. » |

### 6 bis.5 Pannes prévues

| Où | Ce qui se passe |
|---|---|
| Lecture des dossiers (2) | Journal « Erreur » « S5 Statuts – lecture des dossiers impossible, aucun e-mail envoyé » ; rien n'est modifié ; le prochain passage réessaie. |
| Noter le statut (5) | Journal « Erreur » ; rien n'est envoyé ; le dossier sera repris au passage suivant. |
| Journal (6) | Ignoré : l'e-mail part quand même. |
| E-mail (7) | Journal « Erreur » « e-mail non envoyé pour DLP-… : … À renvoyer à la main », avec ancien et nouveau statut. Pas de nouvel essai automatique (le statut est déjà noté) : on évite 60 lignes d'erreur par heure. |

### 6 bis.6 Test du 02/12 (DLP-0007, accord de Nadine dans la demande E09)

| Étape | Résultat |
|---|---|
| Exécution à vide (aucun clic) | Succès, 0 dossier trouvé, 4 opérations |
| Statut DLP-0007 → CV en cours d'étude (ce que fait le bouton CV LU), puis « Exécuter » | Succès, 3,0 s, 7 opérations. Journal **33** « CV lu » (Recruteur, Dossier reçu → CV en cours d'étude) et **34** « E-mail envoyé » (« [Démo] Votre CV est entre les mains de l'équipe », boîte de test) |
| Statut → Entretien proposé (bouton INVITER), puis « Exécuter » | Succès, 2,9 s, 7 opérations. Journal **35** « Invitation envoyée » (CV en cours d'étude → Entretien proposé) et **36** « E-mail envoyé » (« [Démo] Invitation à un entretien – Employé(e) de service – Hôtellerie (F/H/NB) ») |
| 3ᵉ exécution sans changement | 0 envoi, aucune ligne au Journal : pas de doublon |
| Remise en état | DLP-0007 remis en « Dossier reçu » **avec** Dernier statut notifié = « Dossier reçu » (par Claude, connecteur), donc sans e-mail ni ligne Journal ; exécution de contrôle : 0 envoi. Action attendue : « → Lire le CV puis cliquer CV LU ». Lignes Journal 33 à 36 gardées (on n'efface jamais le Journal). |
| Test de Nadine (vrai bouton CV LU + « Exécuter une fois ») | OK : Journal 37 « CV lu » et 38 « E-mail envoyé », e-mail reçu. Dossier remis en état par Claude (statut + Dernier statut notifié). |
| **Retenu et Non retenu (accord de Nadine)** | Candidat de test « Test E09 » (boîte de test de Nadine, alias « +e09 » : adresse réelle donc **pas** de redirection), 2 dossiers créés par le connecteur au statut « Rendez-vous confirmé » : **DLP-0018** (Opérateur attractions) et **DLP-0019** (Serveur / Serveuse). |
| Clôture Retenu (DLP-0018) + Non retenu **sans motif** (DLP-0019), puis « Exécuter » | DLP-0018 : Journal 39 « Clôture – Retenu » et 40 « E-mail envoyé » (« Bonne nouvelle pour votre candidature », envoyé au candidat). **DLP-0019 : rien envoyé**, statut laissé en attente, fiche « ⚠ Choisir le motif de refus communiqué ». |
| Motif « Disponibilités » choisi sur DLP-0019, puis « Exécuter » | Journal 41 « Clôture – Non retenu » (Rendez-vous confirmé → Clôturé – Non retenu) et 42 « E-mail envoyé » (« Réponse à votre candidature – Serveur / Serveuse (F/H/NB) ») |
| Nettoyage (accord de Nadine) | DLP-0018, DLP-0019 et le candidat « Test E09 » supprimés ; Journal 39 à 42 gardé. **Prochain dossier réel : DLP-0020.** |
| Avertissement avec l'adresse du dossier | Nouveau CV lu sur DLP-0007 : Journal 43-44, e-mail « [Démo] » avec la ligne « adresse du dossier : chloe.garcia@example.com ». DLP-0007 remis en « Dossier reçu » (statut + Dernier statut notifié). |

**Pour la démo (scénario B)** : clic CV LU sur DLP-0007 → Make, S5, « Exécuter une fois » → Gmail (boîte de test) → fiche dossier, historique : « CV lu » + « E-mail envoyé ». Même chose avec INVITER sur DLP-0005. Avant chaque répétition : demander à Claude de remettre DLP-0007 et DLP-0005 dans leur état de départ (statut **et** Dernier statut notifié).
Coût : 4 opérations par passage à vide, 7 par dossier traité.

## 6 ter. W4 « P5 – W4 Réservation » (scénario 8940571) — E10

- **Déclencheur** : webhook « P5 – W4 Réservation » (4221796), immédiat. Le site envoie `{"action":"reservation","numeroDossier":"DLP-0002","email":"karim.haddad@example.com","creneauId":"rec41WdEvHrCFl1bs"}` (fonction `API.reservation` de `index.html`, déjà écrite).
- **URL** : `https://hook.eu1.make.com/2acjg5x2i7vdujtjcfaa8qbls575eadl`
- **Principe** : Make **ne croit pas le site**. Le site n'affiche que des créneaux libres, mais entre l'affichage et le clic, un autre candidat a pu réserver, ou le recruteur a pu changer le statut. Make relit donc le dossier **et** le créneau dans Airtable avant d'écrire quoi que ce soit.
- **Ajout E12 (03/12) – compteur d'essais, comme W3 et avec les mêmes clés** : le module 2 calcule aussi `cleN` et `cleE` ; 31-32 lisent les compteurs ; 33 *Trop d'essais ?* → 34 **TROP_ESSAIS** (rien n'est lu ni écrit dans Airtable), sinon filtre « Moins de 5 échecs » sur le module 3 et toute la suite ci-dessous, inchangée. Sur la route INTROUVABLE (25) : 35-36 *Compteur : +1 échec*. Détail et tests : `securite.md` §4.

### 6 ter.1 Modules

| N° | Module (nom affiché dans Make) | Ce qu'il fait | Pourquoi (phrase pour le jury) |
|---|---|---|---|
| 1 | Réception de la demande du site (W4) | Webhook. | Un webhook par service. |
| 2 | Nettoyer la demande | N° en majuscules, e-mail en minuscules, apostrophes retirées ; `formatOk` = « oui » si le N° est rempli, l'e-mail contient « @ » et le créneau est un identifiant Airtable (`rec` + 17 caractères) ; boîte de test. | L'apostrophe est le seul caractère qui pourrait modifier une formule Airtable : on l'enlève avant toute recherche. |
| 3-4 | Chercher le dossier (N° dossier ET e-mail) + Regrouper (0 ou 1) | Même formule que W3 : `AND({N° dossier}='…', LOWER(ARRAYJOIN({E-mail candidat}))='…')`. Garde statut, **Peut réserver**, offre, prénom, nom, intitulé, e-mail, recruteur assigné. | Il faut les deux : un N° seul ne suffit pas pour réserver à la place de quelqu'un. |
| 5-6 | Relire le créneau choisi dans Airtable + Regrouper (0 ou 1) | `RECORD_ID()='rec…'`. Garde **Disponibilité**, offre, libellé, format, durée, début, recruteur du créneau. | La disponibilité vient d'Airtable (formule « Disponibilité »), jamais du site. |
| 7 | Préparer les e-mails | Date du rendez-vous (`10/12/2026 à 11:00`), destinataire (adresse `example.com` → boîte de test), recruteur à prévenir (assigné, sinon celui du créneau). | |
| 18 | **Contrôles : une route par code** (routeur) | 5 routes qui s'excluent, dans cet ordre : | Chaque refus a sa route et son filtre nommé : dans l'historique, on voit tout de suite laquelle a été prise. |
| 8 | → INVALIDE | `formatOk` = non. | |
| 25 | → INTROUVABLE | dossier non trouvé (même réponse si le N° ou l'e-mail est faux). | On ne dit pas lequel des deux est faux. |
| 26 | → NON_INVITE | dossier trouvé mais **Peut réserver ≠ Oui** (statut autre que « Entretien proposé »). | Seul un humain invite ; un candidat ne peut pas réserver de lui-même. |
| 27 | → CRENEAU_PRIS | Peut réserver = Oui, mais créneau **pas « Libre »** (réservé, passé ou inconnu) **ou** pas la **même offre** que le dossier. | Un créneau d'une autre offre est refusé comme s'il était pris. |
| 9 | → **1) Créer l'entretien « Confirmé »** | Seulement si Oui + Libre + même offre. Entretiens : Candidature, Créneau, Statut entretien = `Confirmé`. Le créneau devient aussitôt « Réservé » (formule Airtable). | Rien n'est écrit tant que tout n'est pas contrôlé. |
| 21 | Contre-vérification | Relit le créneau : « Réservations confirmées ». | **Garde-fou anti-double réservation** (voir 6 ter.2). |
| 24 | Créneau toujours à nous ? (routeur) | Plus d'1 réservation → 22 *annuler notre entretien* + 23 *répondre CRENEAU_PRIS*. Sinon → la suite. | |
| 10 | **2) Statut « Rendez-vous confirmé » + Dernier statut notifié** | Une seule écriture : Statut **et** « Dernier statut notifié » = Rendez-vous confirmé. | S5 voit Statut = Dernier statut notifié : il n'écrit pas de 2ᵉ ligne « Statut modifié » et n'envoie rien (point ouvert d'E09 réglé). |
| 11 | **3) Répondre au site** | `{"ok":true,"rendezVous":"10/12/2026 à 11:00 – Visio"}` | Le candidat a sa réponse dès que la réservation est écrite ; Journal et e-mails viennent après. |
| 12 | 4) Journal « Créneau réservé » | **Acteur = Candidat**, Ancien statut « Entretien proposé », Nouveau « Rendez-vous confirmé », Détail avec le libellé, lien au dossier. | C'est le candidat qui a agi, pas Make ni un recruteur. |
| 19 | Deux e-mails indépendants (routeur) | Route 1 : candidat. Route 2 : recruteur. | Si l'e-mail du candidat échoue, le recruteur est quand même prévenu. |
| 13-14 | 5) E-mail au candidat + Journal « E-mail envoyé » | Gmail 12778212. Objet « Entretien confirmé le 10/12/2026 à 11:00 » (préfixe « [Démo] » pour une adresse `example.com`, redirigée vers boîte de test de Nadine (alias « +p5test »)). | Matrice des statuts du dictionnaire §2. |
| 15-17 | 7) Lire le recruteur + 8) E-mail au recruteur + 9) Journal « E-mail envoyé » | Objet « Nouveau rendez-vous DLP-0002 – 10/12 à 11:00 ». Les adresses des recruteurs de démo (`@recrutement-demo.example.com`) partent aussi vers la boîte de test. | Le recruteur n'a rien à surveiller : il est prévenu. |

### 6 ter.2 Deux candidats cliquent sur le même créneau à la même seconde

Make traite les appels en parallèle : sans garde-fou, les deux pourraient voir « Libre » et réserver tous les deux.
Solution : après avoir créé l'entretien, Make **relit le créneau** (module 21). S'il y a plus d'une réservation confirmée, il **supprime son propre entretien** et répond `CRENEAU_PRIS` ; le site affiche « Ce créneau vient d'être réservé… choisissez un autre créneau ».
*Phrase pour le jury : « on écrit, puis on vérifie qu'on est seul ; si on ne l'est pas, on se retire. Au pire, les deux se retirent et le créneau reste libre, mais il n'y a jamais deux candidats sur le même créneau. »*
*Pourquoi pas le traitement « séquentiel » de Make : essayé, il met les appels en file d'attente et le site reçoit « Accepted » au lieu de la réponse JSON (voir `pannes.md`).*

### 6 ter.3 E-mails

| À qui | Objet | Contenu |
|---|---|---|
| Candidat | Entretien confirmé le {date à heure} | « Bonjour {prénom}, votre entretien ({format}, {durée} min) pour le poste {intitulé} est confirmé le {date}. » · « Un empêchement ? Répondez à cet e-mail pour prévenir l'équipe. » · N° de dossier · lien « Voir mon rendez-vous dans Mon suivi » · bandeau « Projet pédagogique fictif… » |
| Recruteur (assigné au dossier, sinon celui du créneau) | Nouveau rendez-vous DLP-XXXX – {JJ/MM à HH:mm} | Dossier, candidat (nom), poste, rendez-vous et durée ; « Le dossier est passé au statut Rendez-vous confirmé. » · lien **« Ouvrir le dossier »** vers la Fiche dossier de l'Interface (`https://airtable.com/appCTd4S5kavBeZUu/paggJVJy4h2PocqmA/` + ID de la candidature ; ajouté le 04/12, Q6 ; il faut être connecté à Airtable) · bandeau |

Adresses fictives (`example.com`) → boîte de test, objet préfixé « [Démo] » et phrase d'avertissement en tête, comme S5. Aucune adresse e-mail n'est écrite au Journal.

### 6 ter.4 Pannes prévues

| Où | Ce qui se passe | Ce que voit le candidat |
|---|---|---|
| Lecture du dossier (3) ou du créneau (5) | `INDISPONIBLE` + Journal « Erreur ». Rien n'est écrit. | « Service momentanément indisponible… » |
| Création de l'entretien (9) | `INDISPONIBLE` + Journal « Erreur » relié au dossier. Rien n'est réservé. | Même message. |
| Contre-vérification (21) | L'entretien créé est **supprimé**, puis `INDISPONIBLE`. | Même message ; le créneau reste libre. |
| Changement de statut (10) | L'entretien créé est **supprimé** (le créneau redevient Libre), `INDISPONIBLE`, Journal « Erreur ». | Même message ; il peut réessayer. |
| Journal (12, 14, 17) | Ignoré : la réservation est faite. | Rien. |
| E-mail candidat (13) | Journal « Erreur … À renvoyer à la main » ; le recruteur est quand même prévenu. | Son rendez-vous est affiché à l'écran et dans « Mon suivi ». |
| E-mail recruteur (16) | Journal « Erreur … À prévenir à la main ». | Rien. |

*Phrase pour le jury : « soit la réservation est complète (entretien + statut), soit rien n'est réservé : W4 défait lui-même ce qu'il a commencé. »*

### 6 ter.5 Test du 02/12 (vrais appels depuis https://magic-talents.vercel.app, navigateur)

| Test | Envoi | Réponse |
|---|---|---|
| Dossier non invité | DLP-0005 + ines.diallo@example.com + créneau libre de son offre (09/12 à 09:30) | `NON_INVITE` (1,2 s) ; rien d'écrit |
| Créneau déjà pris | DLP-0002 + `Karim.Haddad@example.com` avec espace, N° en minuscules + créneau d'Emma (09/12 à 16:00, Réservé) | `CRENEAU_PRIS` (1,1 s) ; e-mail et N° bien normalisés |
| Créneau d'une autre offre | DLP-0002 + créneau libre de l'offre Serveur | `CRENEAU_PRIS` |
| N° d'un dossier + e-mail d'un autre | DLP-0005 + e-mail de Karim | `INTROUVABLE` |
| Injection | `creneauId` = `x' OR '1'='1` | `INVALIDE` |
| **Réservation réussie** | DLP-0002 + karim.haddad@example.com + 10/12 à 11:00 – Visio (rec41WdEvHrCFl1bs) | `{"ok":true,"rendezVous":"10/12/2026 à 11:00 – Visio"}` en **2,6 s** ; exécution 6,0 s, **17 opérations** |
| — Airtable après | | Entretien n° 4 « Confirmé » ; DLP-0002 « Rendez-vous confirmé » + Dernier statut notifié idem ; Peut réserver = Non ; Journal **45** « Créneau réservé » (Candidat), **46** et **47** « E-mail envoyé » (candidat, recruteur Claire Martin, boîte de test) ; W3 : étape 4 et rendez-vous affiché |
| Même demande renvoyée | | `NON_INVITE` : pas de double réservation |
| **Remise en état** (demandée dans E10) | | Entretien n° 4 supprimé (créneau du 10/12 à 11:00 redevenu Libre) ; DLP-0002 Statut **et** Dernier statut notifié = « Entretien proposé » ; contrôle W3 : étape 3, 3 créneaux libres. DLP-0005 jamais modifié. Journal 45 à 47 gardé (on n'efface jamais le Journal). Aucun dossier créé : prochain dossier réel toujours **DLP-0020**. |
| Non testé en vrai | | La double réservation simultanée (module 21) et les routes de panne : la logique est en place, à provoquer en E12 si le temps le permet. |

**Pour la démo (scénario B)** : après INVITER sur DLP-0005 (+ S5), Inès ouvre « Mon suivi » et choisit un créneau → W4. **Avant chaque répétition**, demander à Claude de remettre DLP-0002 / DLP-0005 en état (statut **et** Dernier statut notifié) et de supprimer l'entretien de test pour libérer le créneau.

## 6 quater. W6 « P5 – W6 Complément » (scénario 8952309) — E12b

- **Déclencheur** : webhook « P5 – W6 Complément » (4225592), immédiat. Le site envoie `{"action":"complement","numeroDossier":"DLP-0021","email":"…","cv":{nom,type,taille,contenu}}` (CV au même format que W2 : PDF en base64).
- **URL** : `https://hook.eu1.make.com/igwapa86gdpdkufem877b6awfwjht005`
- **Rôle** : un dossier « Incomplet » (CV manquant) peut recevoir son CV dans les 8 jours. Make le dépose, recalcule **une seule fois** la présélection et le score, et le dossier entre dans la file « À traiter ».
- **Principe** : comme W2 et W4, Make **ne croit pas le site** : il relit le dossier dans Airtable et refait tous les contrôles avant d'écrire.

### 6 quater.1 Modules

| N° | Module (nom affiché dans Make) | Ce qu'il fait | Pourquoi (phrase pour le jury) |
|---|---|---|---|
| 1 | Réception du complément envoyé par le site (W6) | Webhook. | Un webhook par service. |
| 2 | Nettoyer la demande et contrôler les champs | N° en majuscules, e-mail en minuscules, apostrophes retirées ; `champsOk` (action = `complement`, N° rempli, e-mail avec « @ » et « . », CV présent) ; `cvPdf` (type `application/pdf` **et** contenu qui commence par `JVBERi`) ; `cvTailleOk` (≤ 2 796 204 caractères = 2 Mo) ; clés du compteur `cleN` / `cleE` (mêmes que W3 et W4) ; boîte de test. | Mêmes règles que W2 : un seul contrôle du fichier pour tout le projet. |
| 3 → 4 | Champs complets ? → **INVALIDE** | Champ manquant ou mal formé. | Rien n'est lu dans Airtable pour une demande mal formée. |
| 5-6 | Compteur : échecs de ce N° / de cet e-mail dans l'heure | Data store « P5 – Essais suivi » (282631), **partagé avec W3 et W4**. En cas de panne du compteur : on laisse chercher. | On ne peut pas contourner la limite de « Mon suivi » en passant par le complément. |
| 7 → 8 | Trop d'essais ? → **TROP_ESSAIS** | 5 échecs ou plus dans l'heure (N° ou e-mail). Airtable n'est pas interrogé. | Protège contre celui qui essaie des numéros au hasard. |
| 9-10 | Chercher le dossier (N° dossier ET e-mail) + Regrouper (0 ou 1) | Même formule que W3. Garde présélection, date limite, statut, prénom, intitulé, e-mail. | Il faut les deux : un N° seul ne suffit pas pour déposer un fichier dans le dossier de quelqu'un. |
| 11 | Décider : refus (avec son code) ou dépôt du CV | Un seul code, dans cet ordre : `INTROUVABLE` → `RIEN_A_COMPLETER` (présélection ≠ « Incomplet ») → `DELAI_DEPASSE` (« Date limite de complément » passée) → `FICHIER_TYPE` → `FICHIER_TROP_LOURD` → vide. Calcule aussi `demo` (adresse en `@example.com`) et le destinataire de l'e-mail. | Une seule décision, lisible en une ligne ; le premier problème trouvé est celui qu'on annonce. |
| 12 | Contrôles : une route par issue (routeur) | Route **INTROUVABLE** (13) puis 14-15 *Compteur : +1 échec* ; route **autres refus** (16) ; route **tout est bon** (17 à 23). | Seul « introuvable » compte comme un essai raté : un fichier refusé n'est pas une tentative de deviner un dossier. |
| 17 | 1) Déposer le CV dans le dossier (CV_DLP-XXXX.pdf) | « Upload an attachment » avec `toBinary(contenu; base64)`, **même méthode que W2**. | Nom du fichier sans nom ni prénom. |
| 18 | 2) Relire le dossier | Lit les formules « (règles) » **après** le dépôt du CV. | Sinon la formule verrait encore « CV manquant ». |
| 19 | 3) Recopier UNE fois présélection, motif, score et détail | Présélection (règles) → Présélection, Motif (règles) → Motif de présélection, Score (règles) → Score, Détail du score (règles) → Détail du score. **Le statut ne change pas** (il reste « Dossier reçu »). | Seule exception à la règle des valeurs figées : le dossier n'était pas complet. Une 2ᵉ demande reçoit `RIEN_A_COMPLETER`, donc la recopie ne peut pas se refaire. |
| 20 | 4) Répondre au site | `{"ok":true,"numeroDossier":"DLP-0021","statut":"Dossier reçu"}` | Le candidat a sa réponse dès que le dossier est complet ; Journal et e-mail viennent après. |
| 21 | 5) Journal « Présélection calculée » | Acteur « Make (automatique) », lien au dossier, Détail : « DLP-0021 – complément reçu (CV déposé par le candidat) – Prioritaire – 10/10 : … » + motif. | Le recruteur voit dans l'historique que le dossier a été complété et recalculé. |
| 22 | 6) E-mail au candidat « votre dossier est complet » | Gmail (12778212). Objet « Magic Talents – Votre dossier DLP-XXXX est complet ». « Nous avons bien reçu votre CV… complet » · « Une personne de l'équipe va l'étudier » · « Aucune étape d'entretien n'est programmée à ce stade. » · lien `https://magic-talents.vercel.app/#/suivi?n=DLP-XXXX` · bandeau fictif. Adresse `@example.com` → **boîte de test**, objet préfixé « [Démo] » et avertissement avec l'adresse du dossier (comme S5 et W4). | Même boîte, même règle de démo que les autres e-mails. |
| 23 | 7) Journal « E-mail envoyé » | Objet + « boîte de test » ou « envoyé au candidat ». Aucune adresse écrite au Journal. | Minimisation. |

### 6 quater.2 Réponses de W6

| Cas | Réponse |
|---|---|
| Complément accepté | `{"ok":true,"numeroDossier":"DLP-0021","statut":"Dossier reçu"}` |
| Refus | `{"ok":false,"code":"INVALIDE" \| "TROP_ESSAIS" \| "INTROUVABLE" \| "RIEN_A_COMPLETER" \| "DELAI_DEPASSE" \| "FICHIER_TYPE" \| "FICHIER_TROP_LOURD","message":"…"}` |
| Panne | `{"ok":false,"code":"INDISPONIBLE","message":"Complément momentanément impossible"}` |

### 6 quater.3 Pannes prévues (routes d'erreur)

| Où | Ce qui se passe | Ce que voit le candidat |
|---|---|---|
| Recherche du dossier (9) | `INDISPONIBLE` + Journal « Erreur ». Rien n'est écrit. | « Service momentanément indisponible… » |
| Dépôt du CV (17) | `INDISPONIBLE` + Journal « Erreur » relié au dossier (« le dossier reste Incomplet : le candidat peut réessayer »). | Même message ; il peut réessayer. |
| Relecture (18) ou recopie (19) | `INDISPONIBLE` + Journal « Erreur » relié au dossier : « CV déposé mais présélection à recopier à la main ». | Même message. **Limite assumée** : s'il réessaie avant la correction, un 2ᵉ CV peut s'ajouter (le dossier est encore marqué Incomplet). |
| Journal (21, 23) | Ignoré : la réponse est partie. | Rien. |
| E-mail (22) | Journal « Erreur … À renvoyer à la main ; le dossier est bien complet ». | Son dossier est complet à l'écran et dans « Mon suivi ». |

### 6 quater.4 Tests du 03/12 (vrais appels depuis https://magic-talents.vercel.app, navigateur)

| Test | Envoi | Réponse |
|---|---|---|
| Préparation | W2 sans CV : OFF-HOT-01, « Test Complement W6 », `test.w6@example.com` | `{"ok":true,"numeroDossier":"DLP-0021","piecesManquantes":["CV"]}` (3,8 s) ; Journal 68 « Candidature reçue », 69 « Présélection calculée » (Incomplet) |
| Mauvais e-mail | DLP-0021 + `autre@example.com` + PDF | `INTROUVABLE` (1,6 s) ; compteur +1 |
| Fichier non PDF | `dlp-0021` en minuscules + e-mail avec majuscules et espace + « CV » Word | `FICHIER_TYPE` (0,8 s) : N° et e-mail bien normalisés |
| CV absent | DLP-0021 sans `cv` | `INVALIDE` (0,5 s) |
| Dossier déjà complet | DLP-0002 (Karim) + PDF | `RIEN_A_COMPLETER` (1,0 s) ; **rien écrit**, DLP-0002 non modifié |
| **Complément réussi** | DLP-0021 + `test.w6@example.com` + petit PDF | `{"ok":true,"numeroDossier":"DLP-0021","statut":"Dossier reçu"}` en **3,3 s** |
| — Airtable après | | `CV_DLP-0021.pdf` déposé ; Présélection **Prioritaire**, Score **10**, Détail « 10/10 : toutes les exigences déclarées remplies », Motif « Toutes les exigences… » ; Statut toujours « Dossier reçu » ; Action attendue « → Lire le CV puis cliquer CV LU » (entre dans la file) ; Journal **70** « Présélection calculée » et **71** « E-mail envoyé » (« [Démo] … DLP-0021 est complet », boîte de test) |
| Deuxième envoi | même demande | `RIEN_A_COMPLETER` (0,9 s) : pas de 2ᵉ CV, pas de 2ᵉ recalcul |
| W3 après complément | DLP-0021 | étape 1, `piecesManquantes: []` |
| `DELAI_DEPASSE` | | **Non testé en vrai** : aucun dossier Incomplet n'a sa date limite passée (DLP-0001 : 08/12 à 14 h 35, à ne pas toucher). Voir 6 quater.5. |

Coût : W6 ≈ 5 opérations (refus) à 13 (complément + e-mail).

### 6 quater.5 Comment tester `DELAI_DEPASSE` sans toucher à DLP-0001

- **Option A (proposée, rien n'est modifié dans Airtable)** : sur un dossier Incomplet de test, remplacer un instant `now` par `addDays(now; 9)` dans la variable `code` du module 11 (« on fait comme si on était 9 jours plus tard »), envoyer un complément → `DELAI_DEPASSE`, puis remettre `now`. À faire avec l'accord de Nadine (modification temporaire du scénario).
- **Option B (preuve naturelle)** : le 08/12 **après 14 h 35**, envoyer un complément pour DLP-0001 (adresse de Léa) : W6 répond `DELAI_DEPASSE` **sans rien écrire** (le refus est décidé avant le dépôt). DLP-0001 n'est donc pas modifié. Attention : si la soutenance a lieu avant 14 h 35, la limite n'est pas encore passée.

**Pour la démo** : le dossier Incomplet créé le 07/12 au soir (W2 sans CV) → « Mon suivi » → ajouter le CV → frise inchangée, plus de « Il manque : CV » → Interface recruteur : le dossier apparaît dans « À traiter » avec son score → Journal « Présélection calculée » + « E-mail envoyé ».

## 6 quinquies. W5 « P5 – W5 Chatbot » (scénario 8959013) — E13

- **Déclencheur** : webhook « P5 – W5 Chatbot » (4227655), immédiat. Le site envoie
  `{"action":"chatbot","question":"Quels sont les horaires ?","offreRef":"OFF-RES-01","historique":[{"role":"candidat","texte":"…"},{"role":"assistant","texte":"…"}]}` (4 derniers messages au plus ; `offreRef` = `null` si aucune offre n'est ouverte).
- **URL** : `https://hook.eu1.make.com/aopotdaqnk7et3h2499u6dk4t8uwofg5`
- **Rôle** : guide du parcours candidat. L'IA ne répond **qu'avec la FAQ active et la fiche de l'offre**, cite sa source, refuse les demandes discriminatoires et renvoie vers une personne. Si l'IA tombe en panne, Make répond quand même en **mode simplifié** (mots-clés de la FAQ).
- **Prompt système** : `chatbot-prompt-systeme.md`. **Tests** : `chatbot-questions-pieges.md` (15 OK sur 15).
- **Ce que W5 n'écrit pas** : aucune question ni réponse n'est enregistrée (ni Airtable, ni Journal), sauf une ligne « Erreur » sans la question quand l'IA ou Airtable est en panne. *Phrase jury : « le chatbot ne garde pas de trace des conversations : il n'a rien à conserver ni à purger ».*

### 6 quinquies.1 Modules

| N° | Module (nom affiché dans Make) | Ce qu'il fait | Pourquoi (phrase pour le jury) |
|---|---|---|---|
| 1 | Réception de la question du site (W5) | Webhook. | Un webhook par service. |
| 2 | Contrôler la question et la découper en mots | `code` = `INVALIDE` (action ≠ chatbot), `QUESTION_VIDE`, `QUESTION_TROP_LONGUE` (> 500 caractères) ou vide ; `offreRef` en majuscules sans apostrophe ni espace ; `motsQuestion` = la question en minuscules, sans accents ni ponctuation, découpée en mots, sans les petits mots (« le », « de », « comment »…) ; `historique` = 4 lignes « rôle : texte » (500 caractères maximum chacune). | On refuse une demande mal formée avant de payer un appel IA ; l'apostrophe retirée empêche de casser la formule Airtable. |
| 3 | Question valide ? (routeur) | Route 4 **refus du contrôle** : `{"ok":false,"code":"QUESTION_VIDE",…}` ; sinon la suite. | Mêmes codes que le dictionnaire §4. |
| 5 | Lire la FAQ active | Airtable, table FAQ, formule `{Active}`, 50 maximum. | Décocher « Active » dans Airtable retire une réponse du chatbot sans rien supprimer. |
| 6 | Regrouper la FAQ (+ score mots-clés) | Pour chaque ligne : question, réponse, origine, **score** = nombre de mots en commun entre la question et le champ **Mots-clés**, et un bloc de texte pour l'IA. | Le score ne sert qu'au mode simplifié ; il est calculé même quand l'IA marche, pour être prêt si elle tombe en panne. |
| 7 | Lire la fiche de l'offre | Airtable, `AND({Référence}='OFF-RES-01', {Statut offre}='Ouverte')`, 1 maximum. Rien si `offreRef` est vide. | Seule une offre en ligne peut servir de source ; une offre fermée ou en brouillon n'est jamais citée. |
| 8 | Regrouper la fiche (0 ou 1 offre) | Fiche en texte : référence, intitulé, contrat, lieu, heures, **salaire (« non indiquée » si vide)**, horaires, logement, accroche, missions, profil, étapes. | L'IA lit « non indiquée » en toutes lettres : elle sait qu'elle ne doit pas inventer. Les champs internes (statut, annonce réelle, exigences validées, nb de candidatures) ne sont jamais envoyés à l'IA. |
| 18 | **Q4** : lire la vue « Offres ouvertes » | Airtable, table Offres, vue `viwxoLMdSEbWxhwGm` (la même que W1), 20 maximum. | L'IA connaît exactement les offres que le site affiche, ni plus ni moins (une offre fermée ou sans exigences validées n'y est pas). |
| 19 | **Q4** : regrouper la liste courte | Une ligne par offre : intitulé, référence, famille, type de contrat, disponibilités exigées (« aucune » si vide). | Liste courte : pas de missions ni de salaire ici, seulement de quoi orienter vers la bonne fiche. |
| 9 | **Agent IA** (même module que Hopper : « Run an agent », Make's AI Provider) | Modèle **Claude Haiku 4.5** ; Instructions = prompt système ; Input = fiche + **liste des offres en ligne** (Q4) + FAQ + historique + question ; réponse **structurée** : `reponse`, `sources[]` (`type`, `titre`, `ref`), `refus`, `versHumain`. Pas de mémoire de conversation dans Make (l'historique vient du site). | Réponse structurée : Make lit directement si l'IA a refusé ou cité une source, sans interpréter un texte. |
| 15 | Garde-fou de sortie | Si la fiche n'a **pas** de salaire et que la réponse contient « € » ou « euro », la réponse est **remplacée** par la phrase fixe « Cette information n'est pas dans la fiche… » (`versHumain` = true). | Une règle écrite par un humain, vérifiable, en plus du prompt : même si l'IA se trompait, aucun montant inventé ne sortirait. |
| 15 (suite, Q4) | Variable `sources` = `remove(ifempty(9.jsonResponse.sources; emptyarray); null)` | Retire les sources vides que l'IA renvoie parfois quand elle n'a rien à citer : sans ça, `map(…; "titre")` plantait tout le scénario (panne Q4 du 04/12). |
| 16-17 | Fabriquer la réponse puis répondre au site | « Create JSON » (structure 740524) puis « Webhook response » (200, `Content-Type: application/json`, `Access-Control-Allow-Origin: *`). | Make échappe lui-même guillemets et retours à la ligne. |
| 10-14 | **Route d'erreur de l'IA = mode simplifié** | 10 : meilleure ligne de FAQ selon le score ; 11 : si score ≥ 1, réponse de FAQ **recopiée telle quelle** + « Source : … », sinon « Je n'ai pas trouvé… Parler à une personne » ; 12 : répondre au site (`mode: "simplifie"`) ; 13 : Journal « Erreur » (message de l'IA, **sans la question**) ; 14 : arrêter proprement. | Si l'IA est en panne, le candidat a quand même une réponse validée ; le Journal garde la preuve de la panne. |
| 50-52, 70-72, 80-82 | Routes d'erreur Airtable (FAQ, fiche, liste des offres) | `INDISPONIBLE` + Journal « Erreur » + arrêt. | Sans FAQ, Make n'a aucune source : c'est alors le **site** qui passe en mode simplifié avec sa copie de la FAQ (`faq-chatbot.json`). |

### 6 quinquies.2 Réponses de W5

| Cas | Réponse |
|---|---|
| Réponse de l'IA | `{"ok":true,"reponse":"…\n\nSource : Quels sont les horaires de travail ?","source":"Quels sont les horaires de travail ?","sources":[{"type":"FAQ","titre":"Quels sont les horaires de travail ?"}],"mode":"ia","refus":false,"versHumain":false}` |
| Demande discriminatoire ou injection | `ok: true`, `refus: true`, `versHumain: true`, texte de refus poli (dictionnaire §4 : *ce n'est pas une panne*) |
| IA en panne | même forme, `mode: "simplifie"`, réponse de FAQ recopiée (ou « Parler à une personne » si aucun mot-clé ne correspond) |
| Contrôle | `{"ok":false,"code":"QUESTION_VIDE" \| "QUESTION_TROP_LONGUE" \| "INVALIDE","message":"…"}` |
| Airtable en panne | `{"ok":false,"code":"INDISPONIBLE","message":"Chatbot momentanément indisponible"}` |

Écart avec le dictionnaire v1.7 : la réponse contient **en plus** `source` (texte des titres, séparés par « ; ») pour un affichage simple ; `sources[]` reste la liste détaillée.

### 6 quinquies.3 Mode simplifié : la logique par mots-clés (Make et site)

1. **Découper la question** : minuscules, accents retirés, ponctuation remplacée par des espaces, découpage en mots, suppression des petits mots (« le », « de », « comment », « quel »…).
2. **Découper le champ Mots-clés** de chaque ligne de FAQ de la même façon (« horaires, planning, week-end » → horaires / planning / week / end).
3. **Score** = nombre de mots en commun. On garde la ligne qui a le plus grand score.
4. **Score ≥ 1** → on renvoie sa réponse **telle quelle** + « Source : <question de la FAQ> ». **Score 0** → « Je n'ai pas trouvé de réponse… bouton « Parler à une personne » ».
5. **Côté site seulement** (E14, `chatbot-mode-simplifie.js`) : avant le calcul, une liste de **mots sensibles** (enceinte, âge, femmes, origine, religion, voile, handicap, règles, ignore, note…) déclenche directement le refus poli + « Parler à une personne ». *Sans IA, on ne cherche pas à comprendre une demande sensible : on la confie à un humain.*
- **Quand l'utilise-t-on ?** (a) dans Make, quand l'agent IA échoue (route d'erreur) ; (b) dans le site, quand Make ne répond pas (`?panne=1`, délai dépassé, réseau) : le site embarque `espace-candidat/faq-chatbot.json` (export du 03/12).
- **Mots-clés complétés le 03/12** (Airtable, table FAQ) pour que les questions courantes tombent juste : « Comment suivre ma candidature ? » (+ suivre, ma candidature, mon suivi, track) ; « Les postes sont-ils physiques ? » (« météo » remplacé par pluie, froid : la question hors sujet sur la météo tombait sur cette ligne) ; salaire (+ salary, pay) ; logement (+ housing, accommodation) ; horaires (+ hours, schedule) ; contrat saisonnier (+ contrat) ; déroulement de l'entretien (+ se passe, entretien). Réponses et sources inchangées.

### 6 quinquies.4 Tests du 03/12 (vrais appels depuis https://magic-talents.vercel.app, navigateur)

| Test | Résultat |
|---|---|
| Question vide | `QUESTION_VIDE` en 0,5 s, l'IA n'est pas appelée |
| « Comment suivre ma candidature ? » (sans offre) | Réponse FAQ + source, 7,9 s |
| « Quels sont les horaires ? » + OFF-RES-01 | Réponse tirée de la fiche **et** de la FAQ, 2 sources, 7,3 s |
| 15 questions pièges | **15 OK** : `chatbot-questions-pieges.md` |
| Panne de l'IA (vraie, pendant la mise au point : modèle Claude Haiku 5.5 indisponible chez Make) | Route d'erreur : réponse `mode: "simplifie"` reçue par le site, Journal **77** et **78** « W5 Chatbot – IA indisponible… » |

Coût : ≈ 11 opérations par question (≈ 13 crédits avec l'appel IA). Temps : 5,5 à 9 s.

### 6 quinquies.5 Montrer la panne de l'IA au jury (sans casser la démo)
- **Le plus simple** : `?panne=1` dans l'adresse du site → le site n'appelle pas Make et répond avec sa copie de la FAQ (E14).
- **Panne réelle dans Make** (facultatif, à préparer avant) : dans le module 9, choisir le modèle « Claude Haiku 5.5 » (refusé par Make à ce jour) → la question suivante arrive en `mode: "simplifie"` + ligne « Erreur » au Journal ; puis remettre « Claude Haiku 4.5 ». *Modification du scénario : à faire seulement avec l'accord de Nadine, et à vérifier juste avant la soutenance (Make peut ouvrir ce modèle entre-temps).*

## 6 sexies. R0 « P5 – R0 Remise à zéro de la démo » (scénario 8987348) — E17

- **Déclencheur** : aucun webhook, aucune planification : **« Exécuter une fois »** dans Make, avant chaque répétition et une heure avant la soutenance. *Pourquoi : une remise à zéro supprime des données de test ; seule Nadine décide quand.*
- **Durée et coût** : ≈ 4 s, 35 opérations quand il n'y a presque rien à faire.
- **Principe** : une **liste blanche** visible dans Airtable. Nouveau champ **« Dossier de démo (protégé) »** (case à cocher, Candidatures, `fldeAXSoCFhRappEa`), cochée sur DLP-0001 à DLP-0010 (et à cocher sur le dossier Incomplet créé le 07/12 pour W6). *Phrase jury : « R0 ne supprime jamais un dossier coché ; il ne supprime que ce qui est à la fois non protégé et en adresse @example.com. Deux verrous valent mieux qu'un. »*
- **Structure** : module 1 (date) → aiguillage en **7 étapes dans l'ordre** (Make fait chaque route jusqu'au bout avant la suivante).

| Étape | Modules | Ce qu'elle fait | Pourquoi (phrase pour le jury) |
|---|---|---|---|
| A. Statuts | 10-14 | Lit les dossiers protégés ; une **liste de référence** (`switch`) donne le statut de départ de DLP-0001 à DLP-0010 ; écrit Statut **et** Dernier statut notifié **seulement s'ils ont bougé**. | Écrire les deux champs ensemble = S5 ne voit aucun changement : aucun e-mail ne part. N'écrire que ce qui a bougé garde intact le compteur « Jours sans changement » des autres dossiers (vue Relances). |
| B. Entretiens | 20-23 | Supprime tous les entretiens **sauf** ceux de DLP-0003 et DLP-0008 (les 2 de l'état de départ), 30 au maximum. | Supprimer l'entretien suffit : le créneau redevient « Libre » tout seul (formule Disponibilité). |
| C. Dossiers de test | 30-33 | Supprime les dossiers **non protégés ET** en `@example.com` (10 au maximum), CV compris. | Un dossier avec une vraie adresse n'est jamais supprimé par R0 : c'est à faire à la main, avec l'accord de Nadine. |
| D. Fiches candidat | 40-43 | Supprime les fiches `@example.com` restées **sans aucun dossier** (sauf test.purge@example.com), 10 au maximum. | Toujours du plus petit au plus grand, comme S6 : entretien → dossier → candidat. |
| E. Test Purge RGPD | 50-56 | Recrée le candidat « Test Purge RGPD » s'il a été purgé par la démo de S6, ou remet son dernier contact au 15/10/2025. | La démo de S6 peut être rejouée à chaque répétition. |
| F. Compteur d'essais | 60-61 | Vide le Data store « P5 – Essais suivi » (282631). | Les essais ratés de la répétition ne déclenchent pas `TROP_ESSAIS` devant le jury. |
| G. Journal | 70-77 | Cherche la dernière ligne « **Remise à zéro (démo)** » (le repère) ; retire les lignes écrites **depuis** ce repère (100 au maximum) ; écrit une nouvelle ligne « Remise à zéro (démo) » qui résume tout ce qui a été fait. Sans repère (toute première fois) : ne retire rien. | Le Journal n'est jamais effacé en production. R0 ne retire que ce que la répétition a écrit, et laisse une trace de ce qu'il a retiré. Les lignes d'avant le 04/12 (preuves des recettes) ne sont jamais touchées. |

- **Garde-fous** : chaque recherche a une route d'erreur (ligne « Erreur » « R0 Remise à zéro – … » + arrêt de tout) ; chaque suppression ne part que si une fiche a vraiment été trouvée (voir `pannes.md`, 04/12 E17) ; plafonds 10 / 30 / 100 par passage.
- **Ce que R0 ne fait pas** : il n'envoie aucun e-mail, ne touche ni aux offres, ni aux créneaux, ni à la FAQ, ni aux scénarios (il ne rallume rien), ni aux dossiers protégés autrement que pour leur statut.
- **Ordre du 07/12** : répétition → R0 → **ensuite** création du dossier Incomplet pour W6, puis case « Dossier de démo (protégé) » cochée (`kit-demo/avant-scene.md`).

### 6 sexies.1 Tests du 04/12 (accord de Nadine : « test complet »)

| Passage | Préparation | Constat |
|---|---|---|
| 0 (19 h 05) | DLP-0007 mis en « CV en cours d'étude » (Statut + Dernier statut notifié, sans S5) | A et B OK (DLP-0007 remis ; entretiens de test n° 6, 7, 11, 12, 13 supprimés), puis **arrêt en C** : erreur 422 (Journal **112**). Panne → `pannes.md`. Corrigé. |
| 1 (19 h 07) | DLP-0007 de nouveau en « CV en cours d'étude » | **Succès**, 3,9 s, 35 opérations, exécution `268c08a7d5c34473a275e47e1502408f`. Journal **113** : « Statuts remis : 1 (DLP-0007) … Compteur d'essais : vidé … Lignes retirées : 0 (première remise à zéro) ». |
| 2 (19 h 08) | Ligne factice **114** « TEST R0 » ajoutée au Journal | **Succès**, 3,5 s, 35 opérations, exécution `096f9303933e4f848a4e118a85e32cf9`. Journal **115** : « Statuts remis : aucun (déjà en état) … Lignes de répétition retirées : 1 ». Ligne 114 disparue. |

État après les tests : 10 dossiers de démo dans leur état de départ, entretiens n° 1 et 2 seuls, « Test Purge RGPD » présent, compteur d'essais vide. Journal : 112 (erreur du passage 0, gardée comme trace), 113 et 115 (repères). Petit défaut de texte connu : à la toute première remise à zéro, la ligne dit « depuis la remise à zéro du aucune (…) » (sans effet, ne se reproduit plus).

## 7. Erreurs : ce que reçoit le site

| Cas | Réponse de Make | Ce que voit le candidat |
|---|---|---|
| Airtable ne répond pas, vue ou champ renommé | `{ok:false, code:"INDISPONIBLE"}` + ligne « Erreur » au Journal | « Service momentanément indisponible… » |
| Scénario désactivé, invalide ou **connexion expirée** | HTTP 500 « Scenario failed to initialize » | Même message (le site traduit tout statut ≠ 200) |
| N° ou e-mail faux (W3, W4, W6) | `{ok:false, code:"INTROUVABLE"}` | « Dossier introuvable – vérifiez les deux informations » |
| Trop d'essais ratés (W3, W4, W6 : 5 échecs dans l'heure, par N° ou par e-mail – E12) | `{ok:false, code:"TROP_ESSAIS"}` | « Trop d'essais… Réessayez dans une heure » + bouton bloqué 1 min |
| Réservation refusée (W4) | `NON_INVITE`, `CRENEAU_PRIS`, `INVALIDE` | « Réservation impossible… » / « Ce créneau vient d'être réservé… » (`messageErreur` du site) |
| Refus W2 | `INVALIDE`, `FICHIER_TYPE`, `FICHIER_TROP_LOURD`, `OFFRE_FERMEE`, `DOUBLON` | Message propre à chaque code (`messageErreur` du site) |
| Refus W6 (E12b) | `INVALIDE`, `RIEN_A_COMPLETER`, `DELAI_DEPASSE`, `FICHIER_TYPE`, `FICHIER_TROP_LOURD` | À afficher par le site (E12b partie 2) |
| Chatbot (W5, E13) | `QUESTION_VIDE`, `QUESTION_TROP_LONGUE`, `INVALIDE` ; IA en panne → `ok:true` + `mode:"simplifie"` ; Airtable en panne → `INDISPONIBLE` | À afficher par le site (E14) ; `INDISPONIBLE` → mode simplifié du site |
| `?panne=1` / `?panne=w2` dans l'adresse du site | Make n'est pas appelé | Message de panne simulée (inchangé) |
| `?demo=1` | Make n'est pas appelé | Données de démo du site (inchangé) |

**Décision du 02/12 (Nadine)** : le code de panne est **`INDISPONIBLE`** pour W1 à W6. *Un seul mot partout : plus simple à expliquer.*

## 8. Tests réalisés (vrais appels depuis https://magic-talents.vercel.app)

| Test | Résultat |
|---|---|
| W1 | 3 offres (OFF-HOT-01, OFF-RES-01, OFF-ACC-01), exigences, horaires, logement « Non », salaire `null`, 0,7 à 2,8 s |
| W3 DLP-0002 + karim.haddad@example.com | `ok:true`, Karim, « Entretien proposé », étape 3, **3 créneaux libres** |
| W3 mauvais e-mail / N° d'un autre / injection `x' OR '1'='1` | `INTROUVABLE` |
| W3 e-mail en majuscules | trouvé |
| W3 DLP-0005 Inès · DLP-0003 Emma · DLP-0001 Léa | étape 2 sans créneau · rendez-vous affiché · `piecesManquantes: ["CV"]` |
| Panne volontaire W1 (vue inexistante), 01/12 | code de panne + ligne Journal « [422] View … not found » |
| **W2 (02/12)** message vide | `INVALIDE` |
| W2 consentement `false` | `INVALIDE` |
| W2 « CV » qui n'est pas un PDF | `FICHIER_TYPE` |
| W2 offre inconnue | `OFFRE_FERMEE` |
| **W2 cas 1 – Prioritaire** : OFF-HOT-01, week-ends cochés, e-mail en majuscules avec espace | `DLP-0011`, Dossier reçu, Prioritaire, **10/10**, CV « CV_DLP-0011.pdf », 3,4 à 4,2 s ; e-mail en minuscules dans Candidats |
| **W2 cas 2 – À vérifier** : OFF-RES-01, soirées non cochées, prérequis non déclaré, même e-mail | `DLP-0012`, À vérifier, **6/10** « soirées non cochées ; prérequis non déclaré », Mobilité « Oui, si je trouve un logement » ; **même fiche candidat** que le cas 1 (mise à jour, pas de doublon de personne) |
| **W2 cas 3 – Doublon** : cas 1 renvoyé | `DOUBLON`, rien créé, aucun e-mail |
| W2 sans CV (@example.com) | `DLP-0013`, Incomplet, pas de score, `piecesManquantes: ["CV"]`, aucun e-mail (filtre @example.com) |
| W3 sur DLP-0011 + e-mail +p5test | trouvé, étape 1 « Dossier reçu » |
| W2 e-mails réels (accord de Nadine) | `DLP-0014` Prioritaire 10/10 → « Magic Talents – Candidature DLP-0014 bien reçue » ; `DLP-0015` sans CV → « Candidature DLP-0015 – une pièce manque » ; lignes Journal « E-mail envoyé » |
| Nettoyage (accord de Nadine) | DLP-0011 à 0015 et les 3 candidats de test supprimés ; les lignes Journal 15 à 28 sont gardées (on n'efface jamais le Journal). Prochain dossier : **DLP-0016**. |

**Tests E06 (02/12), depuis le site en ligne, webhooks branchés dans le site :**

| Test | Résultat |
|---|---|
| W1 (page d'accueil, sans paramètre) | 3 offres, 0,8 s ; badge « Make : 3/4 services connectés » |
| W3 DLP-0002 + karim.haddad@example.com / faux e-mail | Karim, « Entretien proposé », 3 créneaux (2,3 s) / « Dossier introuvable » (0,7 s) |
| `?panne=1` · `?panne=w2` · `?demo=1` | Aucun appel à Make (sauf W1 en `?panne=w2`, normal) ; messages de panne et saisie conservée ; démo complète avec réservation |
| **W2 de bout en bout** (accord de Nadine) : formulaire en 3 étapes, OFF-HOT-01, alias `+e06`, petit CV PDF | `DLP-0016` en 5,1 s, Dossier reçu, Prioritaire 10/10, `CV_DLP-0016.pdf` ; Journal 29 « Candidature reçue », 30 « Présélection calculée », 31 « E-mail envoyé » |
| Lien « Suivre mon dossier » de l'e-mail, ouvert sur le téléphone de Nadine | N° pré-rempli, frise « Dossier reçu » : OK |
| Nettoyage (accord de Nadine) | DLP-0016 et le candidat « Test Essai » supprimés ; Journal 29 à 31 gardé. Prochain dossier : **DLP-0017**. |

## 9. Anciens éléments du compte

**Fait le 02/12 avec l'accord de Nadine** : les 4 webhooks sans scénario ont été supprimés ; les 12 anciens scénarios ont été rangés dans le dossier « Archives formation » (id 424401), sans être modifiés ni activés ; les deux « Integration Webhooks » s'appellent désormais « Decathlon – Hopper (webhook + Airtable + Gmail) » et « Exercice – Webhook + agent IA ». Connexions en double (13 Airtable, 3 Gmail) : à nettoyer après la soutenance.

## 10. Points ouverts

- ~~Connexion limitée à la base~~ → **fait le 02/12** (connexion 13574773).
- `TROP_ESSAIS` (5 essais par heure) : le site le gère déjà (E12 : pause d'1 min après 5 échecs, message « réessayez dans une heure ») ; côté Make, **fait le 03/12** : Data store « P5 – Essais suivi » (282631), 5 échecs par heure, par N° et par e-mail (`securite.md` §4).
- Si aucune offre n'est ouverte, W1 doit répondre `offres: []` ; non testé.
- **W2 – panne du dépôt du CV non provoquée en vrai** : la route est en place (Journal + Commit + vue Panne W2) mais pas déclenchée. Test proposé (E12 ou répétition) : changer un instant le champ du module 15, envoyer une candidature, vérifier la vue Panne W2, remettre le champ.
- **W2 – mode « confidentiel »** : désactivé pour les tests (on voit les données dans l'historique d'exécution, CV compris). À activer après la soutenance (réglages du scénario) pour ne plus garder les CV dans l'historique Make.
- ~~Site, mode démo sans CV~~ → **aligné en E06 (02/12)** : la démo crée un dossier « Incomplet » avec `piecesManquantes: ["CV"]`, comme Make, et vérifie aussi `OFFRE_FERMEE` dans le même ordre que Make.
- ~~E06 : coller les URLs~~ → **fait en E06 (02/12)** : W1, W2, W3 branchés dans `CONFIG.WEBHOOKS` ; W4 reste vide (**W4 existe depuis E10 : URL à coller en E10 partie 2**). Tant que W4 n'existe pas, « Réserver ce créneau » affiche « La réservation en ligne n'est pas encore ouverte » (code site `RESERVATION_FERMEE`) au lieu d'une fausse réservation de démo.
- **S6 – mode « confidentiel »** : désactivé pour garder la preuve du test. L'historique Make garde 30 jours les données lues avant suppression (nom, e-mail) : **à activer après la soutenance**, sinon la purge laisse une copie dans Make pendant un mois.
- **S6 – activer la planification après la soutenance** (interrupteur ON dans Make) ; d'ici là, purge seulement par « Exécuter une fois ».
- ~~S6 – règle des 8 jours pas encore dans S6~~ → **fait en E12c (03/12)** : partie 2 de S6 (§6.4), testée (§6.5). DLP-0001 protégé par la vue jusqu'au 09/12 (§6.6).
- **S6 – après la soutenance** : DLP-0001 entrera dans la vue le 09/12 ; à la première exécution, il sera supprimé avec la fiche de Léa (aucune autre candidature). C'est le comportement voulu.
- **S6 – `decalageTestJours`** doit rester à **0** (module 1). Vérifier avant d'activer la planification.
- **S6 – garde-fou n° 1 non provoqué en vrai** : il faudrait fausser la vue, ce qui met les données de démo en danger. Preuve donnée par l'historique d'exécution (module 3 : `plusDe12Mois = true` pour le 15/10/2025) et par la formule. Test possible après la soutenance sur une copie de la base.
- **S6 – corbeille Airtable** : une ligne supprimée peut rester restaurable quelque temps dans Airtable (selon l'offre) ; à vérifier et à dire honnêtement au jury si la question vient.
- ~~S5 – Retenu et Non retenu non testés~~ → **testés le 02/12** (§6 bis.6).
- **S5 – le 08/12** : **décision de Nadine (02/12) : « Exécuter une fois »**, la planification reste « à la demande ».
- ~~S5 – W4 (E10)~~ → **fait le 02/12** : W4 écrit Statut et « Dernier statut notifié » = « Rendez-vous confirmé » dans la même écriture.
- **W4 – à coller dans le site (E10 partie 2)** : `reservation: "https://hook.eu1.make.com/2acjg5x2i7vdujtjcfaa8qbls575eadl"` dans `CONFIG.WEBHOOKS`, puis tester depuis « Mon suivi » (DLP-0002) et remettre l'état de départ.
- **W4 – `TROP_ESSAIS`** (5 essais par heure, par N° et par e-mail) : **fait le 03/12**, même Data store et mêmes clés que W3. Réservation réussie rejouée le 03/12 sur DLP-0002, puis remise en état (`securite.md` §4).
- **W4 – mode « confidentiel »** désactivé : à activer après la soutenance.
- **S5 – mode « confidentiel »** désactivé (l'historique Make montre e-mail et prénom 30 jours) : à activer après la soutenance.
- ~~W6 – à brancher dans le site~~ → **fait en E12b partie 2 (03/12)** : `complement` dans `CONFIG.WEBHOOKS` (badge 5/5), encadré « Il manque : CV » + ENVOYER MON CV dans « Mon suivi », `?panne=w6`. **W3 renvoie bien `dateLimiteComplement`** (module 14, modifié le 03/12 à 9 h 42, testé) : la note précédente « W3 ne renvoie pas encore la date limite » était périmée.
- **03/12 – tous les scénarios W1 à W6 et S5 trouvés désactivés** (W3 arrêté à la main vers 10 h 14) : le site affiche « Service momentanément indisponible ». À réactiver sur décision de Nadine, et à vérifier avant chaque répétition (`pannes.md`). → **Réactivés le 03/12 à 13 h 45** (W1, W2, W3, W4, W6 et S5 ; S6 reste désactivé) après avoir vidé la file de W1 (2 demandes de lecture des offres).
- **W6 – `DELAI_DEPASSE` non testé en vrai** : méthode proposée en §6 quater.5.
- ~~W6 – dossier de test DLP-0021~~ → **déjà supprimé** (dossier et candidat « Test Complement W6 », vérifié le 03/12). Prochain dossier réel : **DLP-0022** (puis **DLP-0025** après le test E12c). Test réel du complément depuis le site : **reporté au 07/12 au soir** (décision de Nadine, crédits Make).
- **03/12 – files d'attente vidées** sur W1, W2, W3, W4, W6 (14 demandes, vides ou de test) avant que Nadine rallume les scénarios : une demande en attente s'exécute dès le passage sur ON et coûte des opérations.
- **W5 – branché dans le site le 03/12 (E14, fait ; délai retenu : 15 s au lieu de 20 s)** : `chatbot: "https://hook.eu1.make.com/aopotdaqnk7et3h2499u6dk4t8uwofg5"` dans `CONFIG.WEBHOOKS` (badge 6/6) ; délai d'attente **20 s** pour le chatbot (réponses en 5,5 à 9 s) ; masquer e-mail, téléphone et N° de dossier dans la question **avant** l'envoi (Make ne peut pas le faire : voir `pannes.md`, regex) ; afficher le texte sans les `**` ; mode simplifié local avec `faq-chatbot.json` et `chatbot-mode-simplifie.js`.
- **W5 – mode simplifié de Make sans liste de mots sensibles** : si l'IA est en panne, une question sensible obtient « Parler à une personne » (score 0) ou une réponse de FAQ sans rapport, jamais un texte inventé. La liste de mots sensibles n'existe que dans le site. À ajouter dans Make après la soutenance si besoin.
- **W5 – `faq-chatbot.json`** est une copie de la FAQ au 03/12 : à régénérer si la FAQ change (Airtable fait foi).
- **W5 – mode « confidentiel »** désactivé (l'historique Make garde les questions 30 jours) : à activer après la soutenance.
- **W6 – mode « confidentiel »** désactivé (l'historique Make garde le CV 30 jours) : à activer après la soutenance.
- ~~03/12, 12 h 29 – dossier Make déplacé~~ → **remis au premier niveau le 03/12 à 13 h 45** (« P5 – Magic Talents », 424219, sorti du dossier « Disney » créé par Nadine, qui est maintenant vide).
- **R0 (E17)** : à **désactiver** après la soutenance (inutile hors démo). Le champ « Dossier de démo (protégé) » pourra être supprimé avec les données de test.
