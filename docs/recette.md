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
