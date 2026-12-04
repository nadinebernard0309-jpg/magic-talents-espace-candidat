# Espace recruteur — Interface Airtable « Magic Talents – Espace recruteur » (E08)

Créée le 02/12/2026 avec le connecteur Airtable, dans la base `appCTd4S5kavBeZUu`. **Publiée.**
Aucune ligne de code : l'espace recruteur est une Interface Airtable (décision du 01/12 : vrais comptes protégés, boutons natifs, pas de scénario Make en plus).

| Élément | ID | Lien |
|---|---|---|
| Interface | `pbdXI05OITDL5xI97` | — |
| Page **Accueil** (tableau de bord) | `pagWmf2Zi9geteI9z` | https://airtable.com/appCTd4S5kavBeZUu/pagWmf2Zi9geteI9z |
| Page **Fiche dossier** (détail d'un dossier, plein écran) | `paggJVJy4h2PocqmA` | s'ouvre en cliquant une ligne d'une liste de l'Accueil |
| Page **Tableau de bord** | `pagqn8SutxmXeu0AF` | https://airtable.com/appCTd4S5kavBeZUu/pagqn8SutxmXeu0AF |
| Page **Offres** (responsable) — E11 | `paggy5brEGciJMnmk` | https://airtable.com/appCTd4S5kavBeZUu/paggy5brEGciJMnmk |
| Page **Entretiens à venir** — E11 | `pagNd6AoJurO6LPRH` | https://airtable.com/appCTd4S5kavBeZUu/pagNd6AoJurO6LPRH |
| Page **Claire – Accueil & exploitation** (chargée) — E11 | `pagbGgpqCjDrmYaoW` | https://airtable.com/appCTd4S5kavBeZUu/pagbGgpqCjDrmYaoW |
| Page **Julien – Restauration** (chargé) — E11 | `pagI2g9XhWwqKUAfc` | https://airtable.com/appCTd4S5kavBeZUu/pagI2g9XhWwqKUAfc |
| Fiche **offre (responsable)** — E11 | `pag4bdgozbNIOdFcK` | s'ouvre depuis la page Offres |
| Fiche **offre (chargé)** — E11 | `paguXzlsvzaBIqON9` | s'ouvre depuis « Mes offres » d'un chargé |
| Formulaire **Créer une offre** (autonome) — E11 | `pagdxKmsI9rlRSedG` | https://airtable.com/appCTd4S5kavBeZUu/pagdxKmsI9rlRSedG (**à publier par Nadine**) |
| Interface **Magic Talents – Manager terrain** — E11 | `pbdYSAWODim2HfmCN` | — |
| Page **Marc – Mes entretiens** — E11 | `pagOilDTKYXRQcnSU` | https://airtable.com/appCTd4S5kavBeZUu/pagOilDTKYXRQcnSU |
| Fiche **entretien (manager terrain)** — E11 | `pag7GviYR6stm4YnD` | s'ouvre depuis « Mes entretiens » |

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
- Pages par rôle faites en E11 (§8). Sur le plan gratuit, la démo se fait avec un seul compte qui passe d'une page de rôle à l'autre.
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

## 8. E11 (03/12) : page Offres, Entretiens à venir et droits selon le rôle

### 8.1 Ce qui a changé dans la base

| Table | Champ ajouté | ID | Pourquoi (phrase pour le jury) |
|---|---|---|---|
| Recruteurs | **Rôle** (liste : Chargé(e) de recrutement · Responsable recrutement · Manager terrain · Administrateur) | `fld0w5czzkveJYhJM` | Les droits dépendent du poste, pas d'un texte libre : une liste fermée évite les fautes de frappe. |
| Recruteurs | Marc Dubois, manager terrain fictif (Accueil & exploitation) | `rec2oEy6QE45fZ9wc` | Il fallait un manager pour montrer la page « ses entretiens ». |
| Offres | **Exigences validées** (case, cochée par le responsable) | `fld8E5E5I6p0mzpjL` | Une exigence compte dans le score : seul le responsable confirme qu'elle est vraiment imposée par le poste. Les 3 offres en ligne ont été cochées (exigences fixées au cadrage). |
| Offres | **Étape offre** (formule) | `fldxyZ9GAZ5sokyc8` | Dit en clair « Brouillon : exigences à valider », « Prête », « En ligne », « Fermée » : chacun sait qui doit agir. |
| Créneaux | **Manager terrain** (lien vers Recruteurs) | `fld2bWnEB4EaniKYp` | Rattache le manager aux créneaux de son service ; Make ne le lit pas, l'e-mail part toujours au « Recruteur ». Marc est sur les 4 créneaux « Opérateur animateur attractions ». |
| Entretiens | **Manager terrain** (cumul), **CV**, **Message de motivation**, **Poste**, **Format**, **Rendez-vous** (repris) | `fldHwFZXHEeAfP82e`, `fldq9HqhdOdif9wwJ`, `fldhdcV71IHV5TM8n`, `fldVG7obbxTSDvWax`, `fldn2nQluZk8CoBs2`, `fldgRaOmoRQJCNEvC` | Le manager lit le CV et le message **depuis l'entretien**, sans jamais ouvrir le dossier où sont le score et la présélection. |
| Candidatures | **Famille (texte)** (formule technique) | `fldZ5FeuNQkM4wvIi` | Le filtre d'une page ne sait pas lire un champ repris : il lit cette copie en texte (voir `pannes.md`). |

Rien n'a été supprimé. Aucun scénario Make n'a été modifié : W1 lit toujours la vue « Offres ouvertes » (Statut offre = Ouverte).

### 8.2 Les pages et qui les utilise

| Rôle | Où | Ce qu'il voit / fait | Pourquoi |
|---|---|---|---|
| **Responsable recrutement** (Sonia) | Interface « Espace recruteur » : Accueil, Tableau de bord, **Offres**, **Entretiens à venir** | Tous les dossiers, toutes les offres. Page Offres : onglets *En ligne*, *À valider / brouillons*, *Fermées* ; colonnes Statut, Étape, **Nb candidatures**, Exigences validées. Fiche offre (responsable) : tout est modifiable, y compris **Statut offre** (publier / fermer) et **Exigences validées**. | Il pilote toutes les familles et c'est lui qui engage l'entreprise en publiant. |
| **Chargé(e) de recrutement** (Claire, Julien) | Même Interface, page **« Claire – Accueil & exploitation »** / **« Julien – Restauration »** | « Mes dossiers » : seulement les dossiers de ses familles (Claire : DLP-0001, 0002, 0003, 0010 ; Julien : DLP-0004, 0005, 0006), fiche dossier avec les 4 boutons. « Mes offres » : offres de sa famille, **Fiche offre (chargé)** sans Statut offre ni Exigences validées (seulement « Étape offre », une formule). Il crée une offre avec le formulaire : elle arrive sans statut = brouillon, jamais en ligne. | Besoin d'en connaître : il traite ses familles de bout en bout, mais ne publie pas seul. |
| **Manager terrain** (Marc) | Interface **séparée** « Magic Talents – Manager terrain », page **« Marc – Mes entretiens »** | Seulement ses entretiens « Confirmé » (aujourd'hui : DLP-0003, Emma Rousseau, 09/12 16:00, Visio) : nom, poste, rendez-vous, format, **CV, message**. Fiche entretien en lecture seule. **Aucun** score, présélection, motif ni note interne : ces champs n'existent pas dans la table Entretiens. | Il juge la personne en entretien sans être influencé par un classement. Interface séparée = il n'a même pas de lien vers les pages des recruteurs. |
| **Administrateur** (Nadine) | La base elle-même (éditrice ou propriétaire) | Tout ; paramétrage, Make, droits. Aucune décision sur les candidats. | Séparer celui qui règle l'outil de celui qui décide. |

Filtres « dur » : chaque page utilise un **filtre de page** (*record scope*) posé par le constructeur ; d'après Airtable, les lignes exclues ne sont **jamais envoyées** au navigateur de l'utilisateur (ce n'est pas un simple filtre qu'on peut retirer).

### 8.3 Formulaire « Créer une offre »

Formulaire autonome (`pagdxKmsI9rlRSedG`), bouton « ENREGISTRER LE BROUILLON ». Partie 1 : tous les champs affichés sur le site (intitulé, famille, contrat, lieu, heures, horaires, logement, date de publication, accroche, missions, profil, étapes ; obligatoires). Partie 2 **« Exigences du premier filtre »** avec le rappel : *« Ne cochez une exigence que si le poste l'impose vraiment : elle compte dans l'ordre de lecture des dossiers. »* : disponibilités exigées, français minimum, anglais minimum, prérequis exigé + son libellé, fourchette de salaire (facultative).
- **Lettre obligatoire : volontairement absente.** Le champ a été supprimé le 01/12 (E02c, v1.4 : la lettre n'est plus collectée). La remettre réintroduirait une exigence que ni le site ni Make ne gèrent.
- **Statut offre n'est pas dans le formulaire** : l'offre arrive vide = brouillon. *Pourquoi : quelqu'un qui remplit le formulaire ne peut pas publier par erreur.*

### 8.4 Publier, modifier, fermer (test du 03/12, 7 h 57–8 h 02)

| Étape | Action | Site https://magic-talents.vercel.app/ |
|---|---|---|
| 1 | Offre de test « TEST E11 – Agent d'accueil billetterie » (`recaX5hSU4MvLodjK`, OFF-TEST-E11) créée sans statut → « Brouillon : exigences à valider par le responsable » | 3 offres, **pas** l'offre de test ✓ |
| 2 | Exigences validées ✓ + Statut offre → **Ouverte** → « En ligne sur le site » | **4 offres, l'offre de test en tête** ✓ (W1 en direct) |
| 3 | Statut offre → **Fermée** → « Fermée (retirée du site) » | **3 offres**, l'offre de test a disparu ✓ |
| — | `?panne=1` → « Impossible d'afficher les offres » + RÉESSAYER ✓ ; `?demo=1` → 3 offres de démo ✓ | |

Offres de test supprimées le 03/12 à 8 h 34 avec l'accord de Nadine : OFF-TEST-E11, « Cuisinier (H/F) » OFF-RES-010 (créée en ligne par la valeur par défaut « Ouverte ») et « Cuisinier (H/F) » OFF-RES-05 (test de la référence automatique). Aucune n'avait de candidature ni de créneau. Il reste les 3 offres de démo. Le compteur « N° offre » ne recule jamais : la prochaine offre aura le n° 6 (ex. OFF-RES-06).
*Modifier* = ouvrir l'offre et changer un champ (fiche modifiable). *Publier* / *Fermer* = changer Statut offre dans la fiche responsable, ou avec les boutons ci-dessous.

### 8.5 À faire soi-même dans Airtable (le connecteur ne sait pas)

1. **Publier le formulaire** : ouvrir https://airtable.com/appCTd4S5kavBeZUu/pagdxKmsI9rlRSedG/edit → relire → **Publier** (*Publish*). Le lien du formulaire se partage ensuite aux chargés et au responsable.
2. **Valeur par défaut « Suspendue »** (facultatif ; **jamais « Ouverte »**, voir `pannes.md`) : table Offres → Statut offre → Modifier le champ → valeur par défaut. Sinon, le brouillon reste sans statut, ce qui revient au même (W1 ne lit que « Ouverte »).
3. **Boutons de la Fiche offre (responsable)** (même méthode qu'en E08, §4) : Interfaces → Espace recruteur → Modifier → page Offres → ouvrir une offre → **+ Ajouter un bouton d'action** → *Mettre à jour l'entrée* :
   - **PUBLIER** : Statut offre → Ouverte, avec confirmation « Avez-vous validé les exigences ? L'offre sera visible sur le site. »
   - **FERMER L'OFFRE** : Statut offre → Fermée, avec confirmation « Fermer cette offre ? Elle disparaîtra du site ; les dossiers reçus restent. »
   Ne **pas** ajouter de bouton sur la Fiche offre (chargé). *Fait par Nadine le 03/12 : formulaire publié, boutons PUBLIER et FERMER ajoutés.* Correctif du 03/12 : Statut offre et Exigences validées **retirés** de la Fiche offre (chargé), car la lecture seule n'avait pas été appliquée (voir `pannes.md`).
4. **Comptes et partage** (voir §8.6) : inviter chaque personne avec le bon niveau, puis Publier.

### 8.6 Ce que permet le plan gratuit (à dire au jury, à vérifier dans *Partager*)

- **Filtre de page fixe** (par famille, par manager) : fait, gratuit. C'est ce qui est en place.
- **Filtre « utilisateur connecté »** (*Current user*) : existe, mais seulement sur un champ **Collaborateur**. Il faudrait un champ « Compte Airtable » dans Recruteurs et un lien dossier → chargé. Non retenu : sur le gratuit, peu de comptes et une démo à un seul compte ; les pages nominatives sont plus simples à expliquer.
- **Interfaces séparées** : gratuites ; le partage se règle **par Interface, pas par page**. D'où l'Interface séparée pour le manager. Limite assumée : un chargé invité sur « Espace recruteur » peut ouvrir la page d'un autre chargé ou la page Offres (la fiche responsable laisse changer le statut). En production : une Interface par rôle, ou le forfait payant (permissions plus fines).
- **Partage sans accès à la base** : inviter la personne **depuis l'Interface** (bouton *Partager* de l'Interface), pas depuis la base. Elle n'a alors accès qu'aux pages publiées de cette Interface. Le nombre de collaborateurs et l'existence exacte de cette option dépendent du forfait du moment : **à vérifier dans l'écran Partager avant la soutenance**.
- **Visibilité des boutons selon une condition** : payante (déjà vu en E08).

**Décision du 03/12 (Nadine) : aucun partage réel.** Le cas est fictif : Claire, Julien, Sonia et Marc n'ont pas de compte. La démo se fait avec le compte de Nadine, en passant d'une page de rôle à l'autre. À la soutenance, expliquer comment chaque rôle y accéderait en production :
- **Chargé(e)** : invité depuis *Partager* de l'Interface « Espace recruteur » (accès Interface seulement, pas la base) ; il ouvre sa page « Prénom – Famille ».
- **Responsable** : même Interface ; pages Accueil, Tableau de bord, Offres, Entretiens à venir.
- **Manager terrain** : invité seulement sur l'Interface « Magic Talents – Manager terrain » ; il ne voit jamais l'autre Interface.
- **Administrateur** : collaborateur de la base (propriétaire ou éditeur).
- **Candidat** : aucun compte ; tout passe par le site et Make (N° de dossier + e-mail).

### 8.7 Référence automatique (demande de Nadine, 03/12)

Avant, la référence était tapée à la main (risque de doublon ou de faute). Maintenant :
- **N° offre** (`fldpyGMmLTXiXXm6Q`) : compteur automatique d'Airtable (1 à 4 pour les offres existantes, la prochaine aura 5).
- **Référence calculée** (`fld5GeF0u7CTXGtTP`) : formule `OFF-` + code famille (ACC, RES, HOT) + N° sur 2 chiffres → ex. **OFF-RES-05**.
- **Automatisation « Référence automatique des offres »** (`wflqFAcVYjojyAn2v`) : quand une offre a une famille et pas encore de référence, elle recopie la référence calculée dans **Référence**, une seule fois.
- Le champ **Référence** garde son nom et son contenu : W1 l'envoie au site (adresse `#/offre/OFF-RES-05`) et W2 le contrôle par son nom. **Aucun scénario Make ni le site n'ont été modifiés.** Les 3 offres d'origine gardent OFF-ACC-01, OFF-RES-01, OFF-HOT-01.
- Référence retirée du formulaire et de la fiche offre (chargé).

*Pourquoi une copie figée et pas une formule directe : la référence est l'adresse de l'offre sur le site et la clé contrôlée par Make ; si elle changeait quand on change la famille, les liens partagés et les dossiers en cours ne correspondraient plus.*
*Pourquoi un numéro global et pas un numéro par famille : une formule Airtable ne sait pas compter les offres d'une famille ; le numéro global garantit qu'il n'y a jamais deux fois la même référence.*

**À faire par Nadine** : ouvrir https://airtable.com/appCTd4S5kavBeZUu/wflqFAcVYjojyAn2v → vérifier → **activer** (interrupteur en haut). Republier le formulaire (la Référence en a été retirée).

### 8.8 Démo (phrase pour le jury)

« Je passe d'un rôle à l'autre : Claire ne voit que l'Accueil & exploitation, Julien la Restauration, Marc seulement son entretien avec le CV et le message, sans aucun score. Une offre créée par un chargé reste en brouillon ; le responsable valide les exigences et la publie : elle apparaît sur le site ; il la ferme : elle disparaît. »

## 9. Corrections après tests E15 (04/12)

Tests utilisateurs E15 : espace recruteur noté **1,5/5** (dossiers introuvables, dossier qui « disparaît » après INVITER, bouton INVITER peu visible, publication d'offre introuvable, nouveaux dossiers assignés à personne). Cinq corrections, sans changer d'outil, sans toucher au site ni aux scénarios Make. Statut, Dernier statut notifié, Score, Présélection et Motif de présélection n'ont pas été modifiés.

### 9.1 R1 – « Ma file du jour »
- Pages « Claire – Accueil, exploitation & hôtellerie » (`pagbGgpqCjDrmYaoW`) et « Julien – Restauration » (`pagI2g9XhWwqKUAfc`) : filtre par « Famille (texte) » conservé sur chaque section.
- Section 1 **« Ma file du jour »** : Statut = Dossier reçu ou CV en cours d'étude. Colonnes : Action attendue, N° dossier, Nom candidat, Intitulé offre, Présélection, Score, Jours sans changement. Tri : Présélection, puis Score décroissant, puis Date de candidature (plus ancien d'abord).
- Section 2 **« En cours »** (Entretien proposé, Rendez-vous confirmé) et section 3 **« Clôturés »** (Retenu, Non retenu, le plus récent d'abord, avec le motif communiqué) : un dossier change de section, il ne disparaît jamais.
- Accueil (`pagWmf2Zi9geteI9z`) : grille **« En cours »**, toutes familles, avec le recruteur assigné.
- Vérifié après publication : Claire = DLP-0007, DLP-0001 (file) et DLP-0002, 0008, 0003 (en cours) ; Julien = DLP-0005, DLP-0004 (file).

### 9.2 R2 – Fiche dossier (`paggJVJy4h2PocqmA`) et boutons
- Constat : sur le plan gratuit, l'en-tête de la fiche n'affiche **qu'un bouton** (CV LU) ; les autres sont rangés dans le menu **« ··· »** à côté. C'est la vraie cause de « INVITER peu visible ». Les boutons ne se déplacent pas dans la fiche.
- Correction : libellés numérotés par Nadine dans l'ordre d'usage : **« 1 · CV LU »**, **« 2 · INVITER À UN ENTRETIEN »**, **« 3 · CLÔTURER – RETENU »**, **« 3 · CLÔTURER – NON RETENU »**. Action, confirmation et Make inchangés (S5 lit le Statut, pas le libellé).
- Description en tête du groupe « Dossier » : « Lisez d'abord Action attendue », puis l'ordre des boutons et l'endroit où ils sont (1 visible, 2 et 3 dans le menu ···), puis le rappel S5.
- Formule **« Action attendue »** : cite le numéro du bouton et sa place, par exemple « → 2 · INVITER À UN ENTRETIEN (menu ··· en haut à droite), ou choisir un motif puis 3 · CLÔTURER – NON RETENU ». Elle n'est lue ni par Make ni par le site.

### 9.3 R3 – Publication des offres
- Vue « Offres ouvertes » (`viwxoLMdSEbWxhwGm`, lue par W1) : Statut offre = Ouverte **ET** Exigences validées coché. Une offre non validée n'arrive plus sur le site, même passée en « Ouverte ». Les 3 offres de démo restent en ligne (vérifié).
- Formule « Étape offre » : une offre Ouverte non validée affiche « ⛔ Bloquée : la responsable doit valider les exigences (disponibilités, langues, prérequis) avant la mise en ligne ». Autres libellés : « Brouillon : exigences à valider par la responsable », « Prête : la responsable peut publier ».
- Page Offres (`paggy5brEGciJMnmk`) : « Étape offre » en première colonne ; onglet **« À valider »** = brouillons + offres bloquées ; onglet « En ligne » = ouvertes ET validées.
- Accueil : compteur **« Offres à valider »** ; le compteur « Offres ouvertes » ne compte plus que les offres validées (comme le site).
- Formulaire « Créer une offre » (`pagdxKmsI9rlRSedG`) : message après envoi « Votre offre est enregistrée en brouillon. La responsable recrutement la valide dans Offres > À valider avant sa mise en ligne. » (réglé à la main : Paramètres > Après l'envoi).
- **Test Q5 (04/12, 17 h 55)** : offre de test OFF-RES-07 Ouverte non validée → absente de W1 (3 offres), présente dans « À valider » avec « ⛔ Bloquée… » et comptée dans « Offres à valider » ; une fois « Exigences validées » cochée → présente dans W1 (4 offres). Offre de test fermée puis supprimée avec l'accord de Nadine (04/12, 17 h 56) ; prochaine offre = n° 8. Détail : `pannes.md` (OFF-RES-06).
- Limite : le compteur « Offres à valider » n'ouvre pas l'onglet tout seul (réglage absent du connecteur) ; son sous-titre indique le chemin « Offres > À valider ».

### 9.4 R4 – Automatisation Airtable « Assigner un recruteur » (`wflkXXaGsI1SgdbSB`)
- Déclencheur : création d'une candidature. Une branche par famille : si « Recruteur assigné » est vide, recherche dans Recruteurs du Rôle « Chargé(e) de recrutement » dont « Familles suivies » contient la famille, puis écriture dans « Recruteur assigné ». Accueil & exploitation ou Hôtellerie → Claire Martin ; Restauration → Julien Lefèvre. Aucun nom écrit en dur : c'est la table Recruteurs qui décide.
- Ne touche ni Statut, ni Score, ni Présélection ; ne modifie pas les dossiers existants. Famille vide = rien ne se passe.
- Test intégré par Nadine le 04/12 sur **DLP-0027** (dossier vide créé pour le test, « Données de test » coché) : « Recruteur assigné » = **Julien Lefèvre** ✓. Relancer ensuite le test des conditions ne fait plus rien : le recruteur n'est plus vide (c'est le garde-fou : un dossier déjà assigné n'est jamais réassigné).
- **Automatisation activée** par Nadine le 04/12 (état « déployée »). DLP-0027 supprimé avec l'accord de Nadine (04/12, 12 h 03 ; aucun Journal, entretien ni candidat rattaché). Prochain dossier réel : **DLP-0028**.
- Preuve en démo : le dossier Incomplet créé le 07/12 au soir (W6) doit avoir son recruteur assigné tout seul.

### 9.5 R5 – Page « Comment ça marche » (`pagNnAZxFwY73MGik`, première page)
5 étapes : 1 ouvrir sa page (Claire ou Julien) ; 2 traiter « Ma file du jour » du haut vers le bas ; 3 ouvrir un dossier et suivre « Action attendue » ; 4 après un clic, lancer S5 dans Make (« Exécuter une fois ») pour l'e-mail au candidat ; 5 offre : formulaire « Créer une offre », puis validation par la responsable dans Offres > À valider. Un compteur « Dossiers à traiter ».
Rappel en bas : « Le tri signale, il ne refuse jamais : toute décision est prise par un humain. »
Page créée comme tableau de bord (l'API ne crée pas de page de texte seul), placée en tête du menu à la main.

### 9.6 Limites (plan gratuit / API) – à dire au jury
- Visibilité conditionnelle des boutons, couleurs foncées et codes hex : payants. Remplacés par les numéros sur les boutons, « Action attendue » et l'ordre des sections.
- Un seul bouton visible dans l'en-tête de la fiche, les autres dans « ··· » : compensé par la numérotation et par « Action attendue », qui dit lequel utiliser et où il se trouve.
- L'API ne permet ni de déplacer les éléments d'une fiche, ni de régler le message après envoi d'un formulaire, ni de changer l'ordre des pages, ni de lancer le test d'une automatisation : faits à la main par Nadine.

### 9.7 Phrase pour le jury
« Les tests ont montré que les recruteurs se perdaient. J'ai réorganisé l'espace autour d'une file du jour qui ne perd jamais un dossier, d'un repère "Action attendue" qui dit quel bouton utiliser et où il est, d'une validation obligatoire avant la mise en ligne d'une offre, et d'une assignation automatique selon la famille. Le tri signale, il ne refuse jamais : toute décision est prise par un humain. »
