# Espace recruteur — Interface Airtable « Magic Talents – Espace recruteur » (E08)

Créée le 02/12/2026 avec le connecteur Airtable, dans la base `appCTd4S5kavBeZUu`. **Publiée.**
Aucune ligne de code : l'espace recruteur est une Interface Airtable (décision du 01/12 : vrais comptes protégés, boutons natifs, pas de scénario Make en plus).

| Élément | ID | Lien |
|---|---|---|
| Interface | `pbdXI05OITDL5xI97` | — |
| Page **Accueil** (tableau de bord) | `pagWmf2Zi9geteI9z` | https://airtable.com/appCTd4S5kavBeZUu/pagWmf2Zi9geteI9z |
| Page **Fiche dossier** (détail d'un dossier, plein écran) | `paggJVJy4h2PocqmA` | s'ouvre en cliquant une ligne d'une liste de l'Accueil |
| Page **Tableau de bord** | `pagqn8SutxmXeu0AF` | https://airtable.com/appCTd4S5kavBeZUu/pagqn8SutxmXeu0AF |

---

## 1. Page Accueil (de haut en bas)

| Bloc | Contenu | Pourquoi (phrase pour le jury) |
|---|---|---|
| **À relancer : sans changement depuis plus de 5 jours** | Liste des dossiers au statut Dossier reçu, CV en cours d'étude ou Entretien proposé avec « Jours sans changement » > 5, le plus ancien en premier | Garde-fou « personne n'est oublié » : un dossier qui attend apparaît en premier, quel que soit son score. |
| **Où j'en suis** : 4 compteurs | Nouvelles candidatures depuis 24 h · À traiter · Dossiers incomplets · Entretiens à venir | Le recruteur voit d'abord ce qu'il doit faire, pas toute la base. |
| **Offres** : 1 compteur | Offres ouvertes (Statut offre = Ouverte) | C'est exactement ce que voit le candidat sur le site (même règle que W1). |
| **File « À traiter »** | Dossier reçu ou CV en cours d'étude, hors Incomplet. Tri : Présélection (Prioritaire, puis À vérifier) → Score décroissant → Date de candidature croissante. Lignes colorées par Statut | Le score range la file, il ne trie pas les gens : chaque dossier est lu par une personne. |
| **Nouvelles candidatures depuis 24 h** | Moins de 24 h = Oui, la plus récente d'abord | Même règle que la vue `viwL5vMat8m5rebR8` (E02c) : ce qui vient d'arriver, sans filtre à manier. |

Chaque liste ouvre la **Fiche dossier** au clic : accès direct aux boutons.

Règles des compteurs (identiques aux vues de la base, pour que les chiffres concordent) :
- À traiter = vue « Candidatures _ A traiter » ; Incomplets = Présélection = Incomplet ; Entretiens à venir = Statut = Rendez-vous confirmé (vue « Entretiens à venir »).
- Valeurs relevées le 02/12 à 13 h 10 : **0 · 3 · 1 · 2 · 3**. File : DLP-0007 et DLP-0005 (Prioritaire, 10), puis DLP-0004 (À vérifier, 6).
- « Moins de 24 h » utilise NOW() : quelques minutes de décalage possibles. La liste 24 h restera vide jusqu'au prochain dépôt.

## 2. Fiche dossier

Titre : **N° dossier**. Page **en lecture seule**, sauf 3 champs modifiables : Motif de refus communiqué, Note interne recruteur, Recruteur assigné.
*Pourquoi : le recruteur ne peut pas modifier par erreur ce que le candidat a déclaré, ni la présélection et le score figés par Make ; le Statut ne change que par les boutons.*

| Groupe | Champs |
|---|---|
| Dossier | Nom candidat, Intitulé offre, Statut, Date de candidature, Jours sans changement, Recruteur assigné, **Action attendue** |
| Aide au tri (jamais une décision) | Présélection, Score, Mobilité à aborder ; Motif de présélection, Détail du score (en une ligne) |
| Pièces et déclarations du candidat | CV, Message de motivation ; Disponibilités, Date de début possible, Mobilité déclarée ; Niveau de français, Niveau d'anglais, Autres langues, Prérequis rempli |
| Décision et note interne (recruteur) | Motif de refus suggéré (formule, lecture seule) à côté de **Motif de refus communiqué** (choix du recruteur) ; Note interne recruteur |
| Historique du dossier (Journal) | Tableau des lignes du Journal du dossier : Horodatage, Événement, Acteur, Ancien statut, Nouveau statut, Détail (le plus récent d'abord) |

**Action attendue** (formule créée le 02/12, `fldtEjZ3ACQlfnRbs`) : dit quel bouton utiliser selon le Statut. Par exemple : « → Lire le CV puis cliquer CV LU », « → INVITER À UN ENTRETIEN, ou choisir un motif puis CLÔTURER – NON RETENU », « ⏳ Le candidat choisit son créneau dans Mon suivi ». Elle signale aussi « ⚠ Choisir le motif de refus communiqué » sur un Non retenu sans motif, « ⚠ … (panne W2) » sur un dossier resté en Candidature envoyée, et « Statut inconnu (panne A1) ». Elle apparaît aussi en colonne dans la file « À traiter » et dans « À relancer ».
*Pourquoi : la visibilité des boutons selon le statut est payante ; ce repère gratuit guide le recruteur sans rien décider à sa place.* Le connecteur ne sait pas déplacer un groupe : le repère est donc placé dans le groupe « Dossier » (le premier), à la suite des autres champs.

Masqués (jamais placés sur la fiche) : colonnes `Exig. … (offre)`, `Pts … (calcul)`, formules `… (règles)`, Étape de suivi, Peut réserver, Moins de 24 h, Date limite de complément, E-mail candidat, Données de test, **Lettre de motivation**.
*Lettre : plus collectée depuis la v1.4 (décision du 01/12) ; le message de motivation la remplace. Le champ reste masqué jusqu'après la soutenance.*
« Mobilité à aborder » affiche Oui / Non ; le libellé « Mobilité à aborder en entretien » se règle à la main (§4, étape 13).

## 3. Les 4 boutons : à ajouter à la main

Le connecteur ne sait pas créer de bouton dans une Interface (limite signalée à Airtable le 02/12). Sur le plan gratuit, l'élément **Bouton** avec l'action **« Mettre à jour l'enregistrement »** (*Update record*) fait l'affaire : un clic suffit, aucun scénario Make n'est nécessaire.

| Bouton | Met Statut à | Confirmation | Visible seulement si (si l'option existe sur le plan) |
|---|---|---|---|
| CV LU | CV en cours d'étude | non (réversible, sans conséquence) | Statut = Dossier reçu |
| INVITER À UN ENTRETIEN | Entretien proposé | oui | Statut = CV en cours d'étude |
| CLÔTURER – RETENU | Clôturé – Retenu | oui | Statut = Rendez-vous confirmé |
| CLÔTURER – NON RETENU | Clôturé – Non retenu | oui | Motif de refus communiqué n'est pas vide |

*Pourquoi une confirmation sur les 3 derniers : la clôture déclenchera l'e-mail au candidat (E09) ; la décision reste humaine et ne part jamais par erreur.*
*Pourquoi « Non retenu » n'apparaît qu'avec un motif : le motif est choisi par un humain avant la clôture, jamais deviné par la machine.*

**Vérifié le 02/12 à 13 h 50 : la « Visibilité » des boutons (Règles → Visibilité) demande le forfait Business (payant). Méthode B retenue (gratuite)** : les 4 boutons sont toujours visibles, en haut de la fiche, et **les 4 demandent une confirmation**, CV LU compris (texte : « Marquer le CV comme lu ? Le candidat le verra dans Mon suivi. »). *Sans visibilité, un clic par erreur pourrait faire reculer un dossier : la confirmation l'en empêche.* Dans Airtable, l'action s'appelle **« Mettre à jour l'entrée »** (entrée = ligne), et les boutons se règlent dans le panneau de droite de la fiche, rubrique **Boutons** → **+ Ajouter un bouton d'action** (le + bleu de la fiche, lui, n'ajoute que des champs).
Phrase pour le jury : « Sur le plan gratuit, un bouton ne peut pas apparaître selon le statut : chaque décision demande donc une confirmation, et Make contrôle le motif avant d'envoyer un refus. Le forfait Business afficherait seulement le bon bouton. »

**Méthode B, en détail** : les 4 boutons restent visibles. Le texte de confirmation de « Non retenu » rappelle de choisir le motif. E09 (fait le 02/12) : Make n'envoie l'e-mail de refus que si le motif est rempli ; sans motif, S5 attend sans rien envoyer (la fiche affiche « ⚠ Choisir le motif de refus communiqué ») et l'e-mail part au passage qui suit le choix du motif.

## 4. Étapes à faire soi-même (noms des menus)

Airtable peut être en français ou en anglais : le nom anglais est entre parenthèses.

**Boutons**
1. Ouvrir la base « Projet 5 – Portail recrutement (fictif) », puis l'onglet **Interfaces** en haut.
2. Choisir « Magic Talents – Espace recruteur » et cliquer **Modifier** (*Edit*) en haut à droite.
3. Sur la page Accueil, cliquer une ligne de la file « À traiter » (DLP-0005 par exemple) : la Fiche dossier s'ouvre en mode modification.
4. Dans le panneau de gauche, cliquer **+ Ajouter un élément** (*Add element*), puis **Bouton** (*Button*). Le placer dans le groupe « Dossier », sous le Statut.
5. Dans le panneau de droite : Libellé **CV LU** ; Action **Mettre à jour l'enregistrement** (*Update record*) ; **+ Ajouter un champ** → Statut → **CV en cours d'étude**. Laisser **Demander une confirmation** (*Require confirmation*) décoché.
6. Style du bouton : **Principal** (*Primary*) ; choisir la couleur violette si elle est proposée.
7. Répéter les étapes 4 à 6 pour **INVITER À UN ENTRETIEN** (Statut → Entretien proposé), en cochant **Demander une confirmation**, avec le texte : « Inviter ce candidat à un entretien ? Il pourra réserver un créneau dans Mon suivi. »
8. Ajouter **CLÔTURER – RETENU** (Statut → Clôturé – Retenu), avec confirmation : « Confirmer : candidature retenue ? Le candidat sera prévenu par e-mail. »
9. Placer **CLÔTURER – NON RETENU** dans le groupe « Décision et note interne », sous « Motif de refus communiqué » (Statut → Clôturé – Non retenu), avec confirmation : « Avez-vous choisi le motif de refus communiqué ? Le candidat sera prévenu par e-mail. »
10. Pour chaque bouton, chercher **Visibilité** (*Visibility*) → **Conditions** dans le panneau de droite et régler les conditions du tableau §3. Si l'option est absente ou grisée, c'est la méthode B (§3).
11. Si les boutons sont grisés, c'est que la page est en lecture seule et que le plan ne laisse pas un bouton modifier une page en lecture seule. Dans ce cas : cliquer le fond de la page → **Modifiable** (*Editable*), puis passer chaque champ en **Lecture seule** (*Read-only*), sauf les 3 champs du recruteur.
12. Cliquer **Publier** (*Publish*) en haut à droite.
13. *(Facultatif)* Base → table Candidatures → en-tête de « Mobilité à aborder » → **Modifier le champ** (*Edit field*) → remplacer `"Oui"` par `"Mobilité à aborder en entretien"` et `"Non"` par `""` dans la formule. Le repère ne s'affiche alors que quand il s'applique. Rien d'autre ne lit ce champ (W1 à W3 ne l'envoient pas, le score ne le lit pas).

**Couleurs des statuts : faites par Nadine le 02/12.** Les teintes foncées et les couleurs personnalisées (code hexadécimal) sont réservées aux forfaits payants : seules les teintes claires sont utilisées. Relevé dans la base : Candidature envoyée = gris clair · Dossier reçu = cyan clair · CV en cours d'étude = violet clair · Entretien proposé = rose clair · Rendez-vous confirmé = rouge clair · Clôturé – Retenu = vert clair · Clôturé – Non retenu = orange clair. Libellés intacts (tiret long vérifié).
*Phrase pour le jury : « La charte est reprise là où Airtable le permet sur le plan gratuit ; le site candidat, lui, l'applique au pixel près. »*

**Couleurs des statuts (charte Magic Talents) : méthode d'origine**
Airtable n'accepte que ses ~40 couleurs : on choisit la plus proche. Les lignes de l'Accueil suivent automatiquement. Le connecteur ne sait pas changer ces couleurs (limite signalée à Airtable).

14. Base → table **Candidatures** → en-tête de colonne **Statut** → flèche → **Modifier le champ** (*Edit field*).
15. Cliquer la pastille de couleur de chaque option et choisir :

| Statut | Couleur du site (`COULEURS_STATUT`) | Couleur Airtable à choisir |
|---|---|---|
| Candidature envoyée | `#F2F2F2` gris très clair | gris, 1ʳᵉ nuance (la plus claire) |
| Dossier reçu | `#E6F9F7` menthe | turquoise (*teal*), la plus claire |
| CV en cours d'étude | `#F1EBF9` lavande claire | violet, la plus claire |
| Entretien proposé | `#634198` violet | violet, la plus foncée |
| Rendez-vous confirmé | `#B89CDC` lavande | violet, 2ᵉ nuance |
| Clôturé – Retenu | `#842869` prune | rose (*pink*), la plus foncée |
| Clôturé – Non retenu | `#D3D3D3` gris clair | gris, 2ᵉ nuance |

16. **Enregistrer** (*Save*). Ne jamais toucher au **texte** des options : un tiret court à la place du tiret long casse la frise (panne A1).

## 5. Test du 02/12 (DLP-0007)

| Étape | Résultat |
|---|---|
| Avant : Mon suivi (site en ligne, DLP-0007 + chloe.garcia@example.com) | Frise « Dossier reçu », étape 1 |
| Statut → CV en cours d'étude (ce que fera le bouton « CV lu ») | Étape de suivi = 2 |
| Mon suivi rechargé | **Frise « CV en cours d'étude », étape 2** ✓ (W3 lit Airtable en direct) |
| Remise en état : Statut → Dossier reçu | Frise revenue à l'étape 1 ✓ |

Ce premier test a été fait avec le connecteur, avant la création du bouton.

**Test avec le vrai bouton (02/12, 15 h 04)** : Nadine ouvre DLP-0007 depuis la file, clique **CV LU** puis confirme → Statut « CV en cours d'étude » dans la fiche → Mon suivi (DLP-0007 + chloe.garcia@example.com) affiche **l'étape 2** ✓. DLP-0007 a ensuite été remis en « Dossier reçu » par le connecteur.
À savoir pour la démo : quand le statut correspond déjà à l'action du bouton, Airtable affiche son état « après » (« ✓ CV Lu ») ; sur un dossier « Dossier reçu », on voit « CV LU » sans coche. Avec plus de 2 boutons, les autres sont rangés dans le menu « ··· » en haut de la fiche.
Effet de bord (voir `pannes.md`) : « Dernier changement de statut » de DLP-0007 vaut maintenant 02/12 12 h 06 au lieu du 30/11. Aucune incidence sur la démo.
Aucun e-mail envoyé, aucune ligne au Journal : aucune automatisation n'écoute encore le Statut.

## 6. Limites à dire au jury

- **E09 fait (02/12)** : après un clic, le scénario Make **S5** (« Exécuter une fois ») écrit « CV lu », « Invitation envoyée », « Clôture – … » au Journal (Acteur Recruteur, ancien → nouveau statut) et envoie l'e-mail au candidat (`scenarios-make.md` §6 bis). Ce n'est pas instantané : un clic dans Make, ou une minute si S5 est planifié.
- Champ technique ajouté le 02/12 : « Dernier statut notifié » (écrit seulement par Make) ; ne pas le placer sur la fiche.
- Pas de filtre par recruteur pour l'instant : un seul compte sur le plan gratuit. Les pages par rôle (« Familles suivies ») viendront en E11.
- Un dossier Incomplet sort de la file « À traiter » : il est compté dans « Dossiers incomplets ». La relance est faite par l'e-mail automatique de W2, et la suppression au bout de 8 jours par S6.

## 7. Page « Tableau de bord » (construite le 02/12, validée par Nadine)

Rôle différent de l'Accueil : **l'Accueil dit quoi faire, le Tableau de bord dit où j'en suis.** Il se lit seulement : aucun bouton.

| Bloc | Contenu | Valeur au 02/12 |
|---|---|---|
| Phrase en tête | « Commencez par les dossiers en retard, puis la file À traiter de l'Accueil. » | — |
| À traiter aujourd'hui | Dossier reçu ou CV en cours d'étude, hors Incomplet | 3 |
| En retard | Dossier reçu, CV en cours d'étude ou Entretien proposé, plus de 5 jours sans changement | 0 |
| Entretiens à venir | Rendez-vous confirmé | 2 |
| Décisions prises | Clôturé – Retenu + Clôturé – Non retenu | 2 |
| Barres « Dossiers par statut » | nombre de dossiers par statut, dans l'ordre de la frise | — |
| Prochains entretiens (table Entretiens) | Statut entretien = Confirmé, du plus proche au plus lointain : créneau, N° dossier, candidat | DLP-0003 Emma Rousseau 09/12 16:00 · DLP-0008 Mehdi Benson 10/12 09:30 |

*Pourquoi une page à part : le recruteur qui arrive voit en 5 secondes s'il est en retard, sans mélanger le pilotage et le traitement des dossiers.*
