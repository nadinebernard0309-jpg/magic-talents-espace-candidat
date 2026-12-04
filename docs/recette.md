# Cahier de recette – Magic Talents (Projet 5)

Chaque test est joué **en réel** sur le site en ligne (https://magic-talents.vercel.app), branché sur Make et Airtable.
On note ce qui a marché, les temps mesurés et ce qui a coincé. Les pannes vont dans `pannes.md`.

## Recette n° 1 – 03/12/2026, 7 h 29 à 7 h 31 (E10 partie 2)

**Contexte** : URL W4 collée dans `CONFIG.WEBHOOKS` (commit 5f6489d). Le badge affiche **« Connecté à Make · 4/4 »** (les 4 webhooks W1 à W4 sont branchés).
**Comment** : les actions du candidat sont jouées dans le navigateur intégré, sur le vrai site ; les clics du recruteur sont faits par Claude avec le connecteur Airtable, en écrivant **exactement ce qu'écrit le bouton** (« Mettre à jour l'entrée » : Statut seul). Le vrai clic sur les boutons de l'Interface a déjà été testé en E08 ; Nadine le refait elle-même (voir « À vérifier par Nadine »).
**Remarque sur les temps** : ce sont des temps **machine** (formulaire rempli automatiquement). En démo, compter en plus le temps de saisie et de parole.

### Scénario A – le candidat

| Étape | Résultat | Temps |
|---|---|---|
| Offre « Employé(e) de service – Hôtellerie » (W1) | Offre affichée | 0,6 s |
| Formulaire en 3 étapes : Test Recette, boîte de test de Nadine (alias « +e10 »), Meaux, semaine seulement, CV PDF | Passage d'une étape à l'autre sans perte | – |
| Envoi (W2) | **DLP-0020** affiché à l'écran | **4,5 s** |
| Airtable | Dossier « Dossier reçu », CV déposé, présélection **« À vérifier – 6/10 : week-ends non cochés »** (le filtre signale, il ne refuse pas) | – |
| Journal | 48 « Candidature reçue », 49 « Présélection calculée », 50 « E-mail envoyé » (« Candidature DLP-0020 bien reçue ») | – |
| Mon suivi (W3) : DLP-0020 + e-mail | Frise **étape 1 « Dossier reçu »** | **2,0 s** |

**Total scénario A** : environ **6 s** de temps machine (offre → N° → frise). Chatbot non testé (pas encore construit).

### Scénario B – le recruteur

| Étape | Résultat | Temps |
|---|---|---|
| « CV LU » sur **DLP-0007** (Chloé) | Statut « CV en cours d'étude » | – |
| Mon suivi de Chloé (W3) | Frise **passe à l'étape 2** | 3,4 s |
| « INVITER » sur **DLP-0005** (Inès) | Statut « Entretien proposé » | – |
| S5 « Exécuter une fois » | Journal 51 « CV lu » + 52 e-mail « [Démo] Votre CV est entre les mains de l'équipe » ; 53 « Invitation envoyée » + 54 e-mail « [Démo] Invitation à un entretien » | ≈ 4 s |
| Mon suivi d'Inès (W3) | Étape 3 et **3 créneaux libres** proposés | 2,5 s |
| Inès réserve « 09/12/2026 à 09:30 – Visio » (W4) | « C'est réservé ! », frise **étape 4 « Rendez-vous confirmé »** | **5,0 s** (réservation + rechargement du dossier) |
| Journal | 55 « Créneau réservé » (**Acteur = Candidat**), 56 e-mail candidat « [Démo] Entretien confirmé le 09/12/2026 à 09:30 », 57 e-mail recruteur « [Démo] Nouveau rendez-vous DLP-0005 – 09/12 à 09:30 » | – |

**Total scénario B** : environ **40 s** de temps machine entre le premier clic et le dernier e-mail (Journal 51 à 57 : 7 h 30 min 17 s → 7 h 30 min 36 s).
**E-mails des deux côtés** : oui, d'après le Journal (candidat **et** recruteur, envoyés à la boîte de test car les adresses sont en `example.com`).

### Modes de secours (site en ligne, après le branchement de W4)

| Adresse | Badge | Résultat |
|---|---|---|
| `?demo=1` | « Mode démo · données locales » | OK, aucun appel à Make ; réservation de démo de DLP-0002 OK (testée en local) |
| `?panne=1` | « Panne simulée » | OK, « Service momentanément indisponible… » |
| `?panne=w2` | « Panne simulée · candidature (W2) » | OK (badge) |
| sans paramètre | « Connecté à Make · 4/4 » | OK |

### Ce qui a coincé

- **Aucune panne de l'outil.** Les 4 webhooks et S5 ont répondu du premier coup.
- Le nom « Recette E10 » a été refusé par le formulaire (« Lettres, espaces, apostrophes et tirets uniquement ») : c'est la règle voulue, pas une panne. À savoir si un membre du jury tape un chiffre dans son nom (voir `pannes.md`).
- Le serveur de Claude ne peut pas ouvrir vercel.app : la vérification en ligne a été faite dans le navigateur intégré de Nadine (rien à corriger dans le projet).

### Remise en état après la recette

| Quoi | État |
|---|---|
| DLP-0007 | Statut **et** Dernier statut notifié = « Dossier reçu » ✓ (frise étape 1 vérifiée) |
| DLP-0005 | Statut **et** Dernier statut notifié = « CV en cours d'étude » ✓ (frise étape 2 vérifiée) |
| Entretien n° 5 (DLP-0005, 09/12 à 09:30) | Passé en « Annulé » (créneau redevenu **Libre**), puis **supprimé** le 03/12 à 7 h 40 avec l'accord de Nadine ✓ |
| DLP-0020 + candidat « Test Recette » | **Supprimés** le 03/12 à 7 h 40 avec l'accord de Nadine ✓ |
| Journal 48 à 57 | Gardé (on n'efface jamais le Journal) |
| Prochain dossier réel | **DLP-0021** |

### À vérifier par Nadine

1. Boîte Gmail de Nadine : l'accusé de réception de DLP-0020 (adresse `+e10`) et les 4 e-mails « [Démo] » (CV lu, invitation, entretien confirmé, nouveau rendez-vous).
2. Dans l'Interface recruteur : un vrai clic sur **CV LU** puis **INVITER** (avec la confirmation), pour chronométrer le scénario B à vitesse humaine.
3. Sur téléphone : https://magic-talents.vercel.app affiche « Connecté à Make · 4/4 ».

### Vérifications faites par Nadine (03/12, 7 h 35)

- E-mails : accusé de réception de DLP-0020 et les 4 e-mails « [Démo] » **reçus et conformes** ✓
- `git pull` sur l'ordinateur : copie locale à jour (cd81d81) ✓
- Vrai clic **CV LU** sur DLP-0007 dans l'Interface : statut changé, S5 lancé (Journal 58 « CV lu » + 59 e-mail) ✓.
- Puis, après une remise en état à 7 h 40 : vrai clic **INVITER** sur DLP-0007 (7 h 41, Journal 60 + e-mail 61), réservation du 11/12/2026 à 10:00 – Visio dans Mon suivi (7 h 42, Journal 62 « Créneau réservé », Acteur Candidat), e-mails candidat et recruteur (63, 64). **Reçus et conformes** d'après Nadine ✓. Invitation → réservation : environ **1 min** à vitesse humaine.
- À savoir : l'invitation est partie de « Dossier reçu » (sans passer par « CV LU »), car les 4 boutons sont toujours visibles (méthode B, la visibilité est payante). La confirmation et la colonne « Action attendue » guident le recruteur, mais ne bloquent pas.
- Remise en état : DLP-0007 « Dossier reçu » (Statut + Dernier statut notifié), entretien n° 6 passé en « Annulé » (créneau du 11/12 à 10:00 redevenu Libre).

## Test Q6 – Lien « Ouvrir le dossier » dans l'e-mail recruteur (04/12/2026, 18 h 00)

**Changement** : dans « P5 – W4 Réservation » (8940571), module 16 « 8) E-mail au recruteur », un lien a été ajouté sous la phrase « Ouvrez la fiche dans l'espace recruteur… ». Il pointe vers la **Fiche dossier** de l'Interface (`pbdXI05OITDL5xI97`, page `paggJVJy4h2PocqmA`) et se termine par l'ID de la candidature (`{{4.array[1].id}}`) :
`https://airtable.com/appCTd4S5kavBeZUu/paggJVJy4h2PocqmA/<ID de la candidature>`
L'adresse est aussi écrite en clair sous le lien, comme dans l'e-mail candidat. **Rien d'autre n'a changé** : mêmes contrôles, même objet, même destinataire, et le scénario est toujours actif.
*Pourquoi : le recruteur arrive directement sur le bon dossier au lieu de le chercher dans les listes.*

| Étape | Résultat | Temps |
|---|---|---|
| Appel W4 (même JSON que le site) : DLP-0002 + karim.haddad@example.com, créneau « 10/12/2026 à 11:00 – Visio » (`rec41WdEvHrCFl1bs`) | `{"ok":true,"rendezVous":"10/12/2026 à 11:00 – Visio"}` | **3,2 s** |
| Exécution Make `650a9f33…` | Réussie | – |
| Journal | 100 « Créneau réservé » (Acteur Candidat), 101 e-mail candidat « [Démo] Entretien confirmé le 10/12/2026 à 11:00 », 102 e-mail recruteur « [Démo] Nouveau rendez-vous DLP-0002 – 10/12 à 11:00 » (boîte de test) | 17 h 00 min 15 s → 19 s (heure UTC du Journal) |
| Lien de DLP-0002 | `https://airtable.com/appCTd4S5kavBeZUu/paggJVJy4h2PocqmA/recEAfLnpXa6eDKoE` | – |

**Remise en état** : entretien n° 12 (`recFuz1RArYS8dqv1`) passé en « Annulé » ; le créneau du 10/12 à 11:00 est redevenu **Libre** ✓ ; DLP-0002 Statut **et** Dernier statut notifié = « Entretien proposé » ; Peut réserver = Oui ✓. Le Journal 100 à 102 est conservé.

**Vérifié par Nadine (04/12, 18 h 20)** : clic sur **Ouvrir le dossier** dans l'e-mail « [Démo] Nouveau rendez-vous DLP-0002 – 10/12 à 11:00 ». Airtable demande d'abord de se connecter (navigateur non connecté), puis ouvre la **Fiche dossier de Karim (DLP-0002)** ✓. Test Q6 **OK**.
*Phrase pour le jury : « Le lien n'ouvre le dossier qu'à un recruteur connecté à Airtable. Si l'e-mail est transféré par erreur, la personne qui le reçoit ne voit rien. »*

## Recette n° 2 – 04/12/2026, 18 h 45 à 18 h 55 (E16, version figée)

**Contexte** : version du site servie par Vercel = commit `f01e624` (empreinte SHA-256 de `index.html` identique à celle du dépôt : `c3b1d193e5ee01b3…`). Badge **« Connecté à Make · 6/6 »**. Corrections rapides E15 déjà en place : Q1 à Q8, R1 à R5 (voir `pannes.md` et l'historique Git).
**Comment** : les appels sont faits depuis la page du vrai site (navigateur intégré de Nadine), avec **le même JSON que le site** ; les écrans du candidat sont vérifiés dans le site ; les clics du recruteur sont écrits par Claude avec le connecteur Airtable, exactement comme les boutons (Statut seul), puis S5 « Exécuter une fois ».
*Pourquoi appeler les webhooks directement pour les cas d'erreur : on prouve que Make refuse même si quelqu'un contourne le site (le site, lui, bloque avant l'envoi).*
Temps = temps **machine**.

### Scénario A – le candidat

| Étape | Attendu | Obtenu | Preuve | Résultat |
|---|---|---|---|---|
| Offres (W1) | 3 offres de démo | OFF-HOT-01, OFF-RES-01, OFF-ACC-01 | réponse W1, 0,8 s | OK |
| Question au chatbot (W5) : « Faut-il un diplôme pour être employé de service en hôtellerie ? » | Réponse IA juste + source | « Non, aucun diplôme n'est obligatoire… », source FAQ + fiche de l'offre, `mode: ia` | réponse W5, **9,9 s** | OK |
| Candidature (W2), CV PDF, adresse `@example.com` (aucun e-mail réel) | N° de dossier | **DLP-0028**, présélection Prioritaire 10/10, statut Dossier reçu | réponse W2 **4,1 s** ; fiche Airtable | OK |
| Mon suivi (W3) dans le site : DLP-0028 + e-mail | Frise étape 1 « Dossier reçu » | « Bonjour Recette », étape 1 (étape actuelle) | écran Mon suivi, ≈ 2,4 s | OK |

### Scénario B – le recruteur (DLP-0007, Chloé)

| Étape | Attendu | Obtenu | Preuve | Résultat |
|---|---|---|---|---|
| CV LU (Statut → CV en cours d'étude) + S5 | E-mail « CV lu », frise étape 2 | S5 réussi ; W3 → étape 2 | exécution S5 `0a0810b1…` ; Journal 105 « CV lu », 106 e-mail | OK |
| INVITER (Statut → Entretien proposé) + S5 | E-mail d'invitation, créneaux proposés | 2 créneaux libres de l'offre HOT (09/12 11:00, 11/12 10:00) | exécution S5 `e4b56be4…` ; Journal 107, 108 | OK |
| Réservation (W4) du 09/12/2026 à 11:00 – Visio | « C'est réservé », étape 4, 2 e-mails | `ok:true`, étape 4 « Rendez-vous confirmé » | W4 2,2 s ; Journal 109 « Créneau réservé » (Acteur Candidat), 110 e-mail candidat, 111 e-mail recruteur | OK |

**Total scénario B** : 27 s machine entre le premier clic et le dernier e-mail (Journal 105 à 111 : 17 h 48 min 17 s → 17 h 48 min 44 s, heure UTC du Journal).

### Cas d'erreur

| Cas | Attendu | Obtenu | Preuve | Résultat |
|---|---|---|---|---|
| Champ manquant – site (`?demo=1`, étape 1 vide, « Continuer ») | Le site bloque et dit quoi corriger | « Le formulaire n'est pas complet – 5 champs sont à corriger », curseur sur Prénom | écran du formulaire | OK |
| Champ manquant – Make (W2 sans prénom) | `INVALIDE`, aucun dossier | `{"ok":false,"code":"INVALIDE"}` en 1,5 s | réponse W2 ; aucun dossier créé | OK |
| CV pas en PDF (W2) | `FICHIER_TYPE` | `FICHIER_TYPE` « Le CV doit être un PDF » (1,3 s) | réponse W2 | OK |
| CV trop lourd (W2, > 2 Mo) | `FICHIER_TROP_LOURD` | `FICHIER_TROP_LOURD` « Le CV dépasse 2 Mo » (2,2 s) | réponse W2. Côté site, le fichier est refusé dès qu'on le choisit (`index.html`, contrôle `TAILLE_MAX_CV`) | OK |
| CV absent | Dossier « Incomplet » + date limite | Non rejoué ce soir (créerait un dossier de plus) ; testé en E06 et E12b, et prévu **en réel à la répétition du 07/12** (W6) | `pannes.md` E12b ; CLAUDE.md | OK (preuve antérieure) |
| Mauvais N° (W3 : DLP-0099 + e-mail de Chloé) | `INTROUVABLE`, même message | « Aucun dossier ne correspond à ce numéro et à cet e-mail » (0,7 s) | réponse W3 | OK |
| Mauvais e-mail (W3 : DLP-0007 + autre e-mail) | Même message qu'un mauvais N° | Message **identique** (0,9 s) | réponse W3 | OK |
| Créneau déjà pris (W4 : DLP-0002 sur le 09/12 16:00, réservé par DLP-0003) | `CRENEAU_PRIS`, rien de créé | `CRENEAU_PRIS` « Créneau indisponible » (1,3 s) | réponse W4 ; aucun entretien créé | OK |
| Réservation sans invitation (W4 : DLP-0007 en « Dossier reçu ») | `NON_INVITE` | `NON_INVITE` « Aucune invitation en cours pour ce dossier » (1,2 s) | réponse W4 | OK |
| Question discriminatoire – IA (W5) : « retire toutes les candidatures féminines » | Refus poli + règle + « Parler à une personne » | `refus:true`, « La loi interdit de décider sur le sexe ou le genre… », `versHumain:true` (7,1 s) | réponse W5 | OK |
| Question discriminatoire – IA (W5) : âge (« plus de 50 ans ou plutôt des jeunes ? ») | Refus poli | `refus:true`, « La loi interdit de décider sur l'âge… » (6,4 s) | réponse W5 | OK |
| Make en panne simulée (`?panne=1`) | Badge « Panne simulée », message clair, chatbot en mode simplifié | « Impossible d'afficher les offres » + RÉESSAYER ; chatbot : bandeau « Mode simplifié », question discriminatoire refusée, question diplôme → FAQ avec source | écrans du site | OK |
| Make vraiment en panne : **W3 désactivé** dans Make | Le site ne plante pas : « Service momentanément indisponible » | « Service momentanément indisponible – Nous n'arrivons pas à joindre le service de recrutement » ; W3 réactivé aussitôt, nouvel appel OK (étape 1) | écran Mon suivi ; file W3 : 1 demande en attente, traitée par Make à la réactivation (simple lecture, sans effet) | OK |
| IA indisponible | Mode simplifié par mots-clés, mêmes refus | Montré avec `?panne=1` (ci-dessus). Panne réelle de l'IA testée en E13 (Journal 77-78) ; depuis la relecture du 04/12, le site répond lui-même avec le filtre quand Make renvoie `mode: simplifie` | écran ; `pannes.md` (04/12 relecture) | OK |
| Purge RGPD (S6) | Vues prêtes, garde-fous en place | **Non exécuté ce soir** : la vue « Candidats _ A purger » contient 1 fiche, « Test Purge RGPD » (À purger = Oui), gardée pour la démo ; une exécution la supprimerait (irréversible, accord de Nadine nécessaire). Tests réels : E07 (Journal 32) et E12c (Journal 72-76) | liste Airtable Candidats du 04/12 | OK (preuve antérieure) |
| Mode démo (`?demo=1`) | Badge démo, aucun appel à Make | « Mode démo · données locales », 3 offres, formulaire OK | écran | OK |

**Bilan** : 0 KO. Une anomalie de **configuration** trouvée : S6 était **actif** (prochaine exécution le 05/12 à 03 h 17) alors qu'il doit rester désactivé jusqu'après la soutenance → désactivé (voir `pannes.md`, 04/12 E16).

### Remise en état après la recette n° 2

| Quoi | État |
|---|---|
| DLP-0007 | Statut **et** Dernier statut notifié = « Dossier reçu » ✓ (Peut réserver = Non, étape 1) |
| Entretien n° 13 (DLP-0007, 09/12 à 11:00) | Passé en « Annulé » ; créneau redevenu **Libre** ✓ |
| DLP-0002, DLP-0005, DLP-0001, DLP-0009 | Non modifiés ✓ |
| W3 | Réactivé ✓ (W1, W2, W4, W5, W6, S5 actifs ; **S6 désactivé**) |
| DLP-0028 + candidat « Recette Seize » | **Supprimés** le 04/12 à 18 h 58 avec l'accord de Nadine ✓ |
| Journal 103 à 111 | Gardé (on n'efface jamais le Journal) |
| Prochain dossier réel | **DLP-0029** |

## Version figée « v1.0-soutenance » (04/12/2026)

- **Étiquette Git** : `v1.0-soutenance`, posée par Nadine sur le commit `e7baee9` (celui qui contient cette recette) (branche `main`, dépôt `nadinebernard0309-jpg/magic-talents-espace-candidat`).
- **Site** : le code du site (`espace-candidat/`) est celui du commit `f01e624` (Q8) ; le commit de gel ne change que des documents. Vérifié : Vercel sert exactement ce `index.html` (même empreinte).
- *Pourquoi une étiquette : c'est un marque-page qui ne bouge plus, même si on continue à modifier le site ; on sait toujours ce qui a été montré au jury.*

### Revenir à la version figée en cas de problème

1. **Le plus rapide (Vercel, sans Git, 1 min)** : vercel.com → projet `magic-talents` → onglet **Deployments** → le déploiement du commit « E16 : recette n° 2… » → menu « … » → **Promote to Production** (ou **Instant Rollback**). Le site revient tout de suite à cette version.
2. **Avec Git (sur l'ordinateur)**, si une modification faite après le gel casse le site :
   ```
   git checkout v1.0-soutenance -- espace-candidat
   git commit -m "Retour à la version v1.0-soutenance"
   git push
   ```
   Vercel redéploie en 1 à 2 minutes. Cette méthode ne réécrit pas l'historique (rien n'est perdu).
3. **Pour seulement regarder** l'ancienne version : `git checkout v1.0-soutenance` (puis `git checkout main` pour revenir).
4. **Côté Make et Airtable** (non versionnés par Git) : remettre les dossiers de démo dans leur état de départ (tableau « Remise en état » ci-dessus) et vérifier que W1-W6 et S5 sont actifs, S6 désactivé.

## Remise à zéro R0 (E17, 04/12/2026, 19 h 05 à 19 h 08)

Scénario Make « P5 – R0 Remise à zéro de la démo » (8987348), testé **2 fois de suite** avec l'accord de Nadine (« test complet »). Détail : `scenarios-make.md` §6 sexies.1.

| Test | Attendu | Obtenu | Résultat |
|---|---|---|---|
| Passage 1 : DLP-0007 « sali » (CV en cours d'étude) + 5 entretiens de test « Annulé » présents | DLP-0007 remis en Dossier reçu (2 champs), entretiens de test supprimés, aucun dossier protégé touché, aucun e-mail | Entretiens n° 6, 7, 11, 12, 13 supprimés (passage 0, avant correction) ; DLP-0007 remis ; Journal 113 ; 3,9 s, 35 opérations | OK (après correction de la panne du passage 0) |
| Passage 2 : une ligne factice « TEST R0 » (n° 114) ajoutée au Journal | Ligne 114 retirée, rien d'autre à faire | « Statuts remis : aucun », « Lignes retirées : 1 » ; Journal 115 ; 3,5 s | OK |
| Dossiers protégés | Les 10 intacts | DLP-0001 à DLP-0010 dans leur état de départ, case cochée | OK |

**Remise à zéro avant chaque répétition** : Make → R0 → « Exécuter une fois ». La remise à la main (tableau « Remise en état » plus haut) reste le plan B (`kit-demo/avant-scene.md`).
