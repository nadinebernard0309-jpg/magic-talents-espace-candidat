# Dictionnaire de données — Magic Talents (Projet 5)

**Version 1.3 — 01/12/2026 (score de priorité et mobilité ajoutés, §8 ; à mettre en place en E02b et E03b).** Document de référence unique pour le site (`espace-candidat/index.html`), Make (W1 à W6, S5, S6) et Airtable (`appCTd4S5kavBeZUu`).
Règle : **Airtable fait foi pour les noms et les valeurs.** Si le site ou Make dit autre chose, c'est le site ou Make qu'on corrige.
Relevé fait le 01/12 dans la base (schéma réel), dans `index.html` (version du 30/11) et dans le module Airtable de Make (v3).
Ce document ne modifie rien : les écarts sont listés en section 6, ils seront corrigés en E02 (base) et E03 (site).

Légende des colonnes
- **Rempli par** : C = candidat (via le site), M = Make, R = recruteur (Interface Airtable), F = formule Airtable (calcul automatique).
- **Utilisé par** : Filtre = règles de présélection · Recruteur = fiche dossier / file · Frise = « Mon suivi » · Chatbot · RGPD = purge S6 · E-mail.
- **Oblig.** : obligatoire côté site (le formulaire bloque l'envoi s'il manque). Make revérifie toujours : le site ne fait pas foi.

---

## 1. Dictionnaire, service par service

### W1 `offres` — lire les offres ouvertes (table Offres, vue « Offres ouvertes » `viwxoLMdSEbWxhwGm`)

Le site n'envoie rien. Make renvoie seulement les offres au statut « Ouverte », et seulement les champs publics.

| JSON (site) | Champ Airtable exact | Type | Valeurs autorisées | Rempli par | Utilisé par |
|---|---|---|---|---|---|
| `id` | (ID de ligne `rec…`) | texte | ex. `recdLjpUrH8POEafQ` | Airtable | W2, W3 (lien dossier ↔ offre) |
| `ref` | Référence | texte | `OFF-ACC-01`, `OFF-RES-01`, `OFF-HOT-01`… | R | Adresse `#/offre/REF`, chatbot |
| `intitule` | Intitulé | texte | — | R | Site, e-mails |
| `famille` | Famille de métiers | liste | `Accueil & exploitation` · `Restauration` · `Hôtellerie` | R | Filtre du site, droits recruteur |
| `contrat` | Type de contrat | liste | `CDI` · `CDD` · `CDD saisonnier` · `Alternance` | R | Site, chatbot |
| `lieu` | Lieu | liste | `Chessy` · `Marne-la-Vallée` | R | Site |
| `heures` | Heures par semaine | nombre entier | ex. 35 (les 3 offres de démo = 35) | R | Carte d'offre *(champ créé en E02, 01/12)* |
| `datePublication` | Date de publication | date `AAAA-MM-JJ` | — | R | Tri des offres |
| `resume` | Accroche | texte long | — | R | Carte d'offre |
| `missions` | Missions | texte long, lignes « - » | — | R | Fiche, chatbot |
| `profil` | Profil recherché | texte long, lignes « - » | — | R | Fiche, chatbot |
| `etapes` | Étapes du recrutement | texte long, lignes « - » | — | R | Fiche |
| `salaire` *(nouveau)* | Fourchette de salaire affichée | texte | vide = `null` | R | Fiche + chatbot (jamais inventé) |
| `horaires` *(v1.3)* | Horaires affichés | texte ≤ 160 | ex. « Amplitude de 6 h à 2 h, week-ends et jours fériés » | R | Fiche (« Ce qu'il faut savoir avant de postuler »), chatbot |
| `logement` *(v1.3)* | Logement proposé | liste | `Oui` · `Non` | R | Fiche, chatbot (les 3 offres de démo = `Non`) |
| `exigences.disponibilites` *(nouveau)* | Disponibilités exigées | liste multiple | `Semaine` · `Week-ends` · `Soirées` · `Vacances scolaires` · `Juillet-août` | R | Affichage « ce qui sera vérifié » + formulaire |
| `exigences.francais` *(nouveau)* | Niveau de français minimum | liste | `A1` `A2` `B1` `B2` `C1` `C2` ou vide | R | idem |
| `exigences.anglais` *(nouveau)* | Niveau d'anglais minimum | liste | `A1` `A2` `B1` `B2` `C1` `C2` ou vide | R | idem |
| `exigences.prerequis` *(nouveau)* | Prérequis exigé | case | `true` / `false` | R | Affiche la case « prérequis » du formulaire |
| `exigences.libellePrerequis` *(nouveau)* | Libellé du prérequis | texte | ex. « CAP restauration (ou équivalent) ou au moins 3 mois d'expérience » | R | Texte de la case |
| `exigences.lettreObligatoire` *(nouveau)* | Lettre obligatoire | case | `true` / `false` | R | Rend la lettre obligatoire dans le formulaire |
| — | Statut offre | liste | `Ouverte` · `Suspendue` · `Fermée` | R | Filtre de la vue W1 (jamais envoyé) |
| — | Annonce réelle de référence | texte long | — | R | Interne seulement (jamais envoyé) |

*Pourquoi envoyer les exigences au site : le candidat voit avant de postuler ce qui sera vérifié, et le formulaire n'affiche que les champs utiles à cette offre (moins de dossiers « À vérifier »).*

### W2 `candidature` — déposer une candidature (tables Candidats + Candidatures + Journal)

| JSON (site) | Champ Airtable exact (table) | Type | Valeurs autorisées | Oblig. | Rempli par | Utilisé par |
|---|---|---|---|---|---|---|
| `offreId` | Offre (Candidatures, lien) | ID `rec…` | une offre « Ouverte » | oui | C → M | Tout le dossier |
| `offreRef` | — (contrôle) | texte | doit correspondre à `offreId` | oui | C | Make vérifie la cohérence |
| `prenom` | Prénom (Candidats) | texte ≤ 60 | — | oui | C | E-mails, frise |
| `nom` | Nom (Candidats) | texte ≤ 60 | — | oui | C | Recruteur |
| — | Nom complet (Candidats) | texte | « Prénom Nom » | — | M | Recruteur |
| `email` | E-mail (Candidats) | e-mail, minuscules | — | oui | C | Suivi (clé), e-mails, doublon |
| `telephone` | Téléphone (Candidats) | téléphone ≤ 20 | — | oui | C | Recruteur (entretien au format « Téléphone ») |
| `ville` | Ville (Candidats) | texte ≤ 80 | ville seulement, jamais l'adresse | oui *(décision 01/12)* | C | Recruteur : mobilité et logement à aborder en entretien (candidat loin du site). **Jamais par le filtre ni par le score** (lieu de résidence = critère de discrimination interdit) |
| `mobilite` *(v1.3)* | Mobilité déclarée (Candidatures) | liste | `Oui` · `Oui, si je trouve un logement` · `Je ne sais pas encore` | oui | C | Recruteur (repère « Mobilité à aborder »). **Jamais le filtre ni le score** |
| `disponibilites` *(nouveau)* | Disponibilités (Candidatures) | tableau | `Semaine` · `Week-ends` · `Soirées` · `Vacances scolaires` · `Juillet-août` (mots exacts) | au moins 1 | C | **Filtre**, recruteur |
| `dateDebut` *(remplace `disponibilite`)* | Date de début possible (Candidatures) | date `AAAA-MM-JJ` | aujourd'hui ou plus tard | oui | C | Recruteur |
| `francais` *(nouveau)* | Niveau de français (Candidatures) | liste | `A1` `A2` `B1` `B2` `C1` `C2` `Langue maternelle` | oui | C | **Filtre**, recruteur |
| `anglais` *(valeurs changées)* | Niveau d'anglais (Candidatures) | liste | `A1` `A2` `B1` `B2` `C1` `C2` | oui | C | **Filtre**, recruteur |
| `autresLangues` *(nouveau)* | Autres langues (Candidatures) | texte ≤ 120 | — | non | C | Recruteur (jamais le filtre) |
| `prerequis` *(nouveau)* | Prérequis rempli (Candidatures) | `true`/`false` | — | si l'offre l'exige | C | **Filtre**, recruteur |
| `motivation` | Message de motivation (Candidatures) | texte 30–1 500 | — | oui | C | Recruteur |
| `cv` *(nouveau)* | CV (Candidatures, pièce jointe) | objet fichier (voir §5) | PDF, ≤ 2 Mo | oui | C → M | **Filtre** (Incomplet si absent), recruteur |
| `lettre` *(nouveau)* | Lettre de motivation (Candidatures, pièce jointe) | objet fichier ou `null` | PDF, ≤ 2 Mo | si l'offre l'exige | C → M | **Filtre**, recruteur |
| `consentement` | Consentement RGPD (Candidats) | `true` | doit valoir `true` | oui | C | RGPD (preuve) |
| `source` | Source (Candidatures) | liste | **`Portail web`** · `Saisie manuelle` | oui | C | Statistiques |
| — | Statut (Candidatures) | liste | voir §2 | — | M | Frise, files |
| — | Date du dernier contact (Candidats) | date | date du jour | — | M | **RGPD** (purge à 12 mois) |
| — | Présélection (Candidatures) | liste | `Prioritaire` · `À vérifier` · `Incomplet` | — | M (copie figée) | File recruteur |
| — | Motif de présélection (Candidatures) | texte long | copie de « Motif (règles) » | — | M (copie figée) | Fiche recruteur |
| — | Score (Candidatures) *(v1.3)* | nombre 0 à 10, 1 décimale | copie de « Score (règles) » ; vide si Incomplet | — | M (copie figée) | Tri de la file recruteur |
| — | Détail du score (Candidatures) *(v1.3)* | texte | copie de « Détail du score (règles) » | — | M (copie figée) | Fiche recruteur |
| — | Données de test (Candidats, Candidatures) | case | — | — | M (coché pendant les tests) | Nettoyage après soutenance |
| `site_web` | — | piège à robots | doit rester vide | — | — | Le site ignore l'envoi s'il est rempli |

Champs calculés par Airtable (personne ne les écrit) : N° dossier (`DLP-` + ID sur 4 chiffres), Date de candidature, Dernier changement de statut, Peut réserver, Jours sans changement, Étape de suivi, Motif (règles), Présélection (règles), Score (règles), Détail du score (règles), Mobilité à aborder *(v1.3)*, colonnes `Exig. … (offre)`, recherches E-mail candidat / Nom candidat / Intitulé offre / Famille.

Champs **réservés au recruteur**, jamais envoyés au site ni au chatbot : Note interne recruteur, Recruteur assigné, Présélection et Motif (décision 01/12 : jamais montrés au candidat), Score, Détail du score, Mobilité déclarée et Mobilité à aborder (v1.3).

**À retirer** (justification en une phrase chacun) :
- **`experience` (formulaire)** : aucune colonne ne la reçoit et le filtre ne la lit pas ; le prérequis « 3 mois d'expérience » est déjà couvert par la case Prérequis rempli → donnée collectée puis perdue, contraire à la minimisation.
- **`offreIntitule` (JSON)** : Make relit l'intitulé dans Airtable ; une valeur envoyée par le site n'est pas fiable.
- **« Délai de disponibilité (ancien) » (Airtable)** : remplacé par « Date de début possible », il n'est plus rempli par personne (suppression d'un champ = action irréversible, à faire avec ton accord en E02).
- **Choix « Dossier clôturé » dans la formule « Étape de suivi »** : ce statut n'existe plus, la ligne est morte (sans danger, à nettoyer en E02).

### W3 `suivi` — consulter son dossier

| JSON (site → Make) | Champ Airtable | Type | Règle |
|---|---|---|---|
| `numeroDossier` | N° dossier | texte `DLP-0000` | normalisé par le site (majuscules, 4 chiffres) |
| `email` | E-mail candidat | e-mail | normalisé en minuscules |

Recherche Make : `AND({N° dossier} = "…", LOWER(ARRAYJOIN({E-mail candidat})) = "…")`. Les deux doivent correspondre, sinon `INTROUVABLE` (même message dans les deux cas).

| JSON (Make → site) | Champ Airtable | Utilisé par |
|---|---|---|
| `dossier.numero` | N° dossier | Frise |
| `dossier.prenom` | Prénom (Candidats) | « Bonjour Karim » |
| `dossier.intitule` | Intitulé offre | Frise |
| `dossier.statut` | Statut (valeur exacte, §2) | Frise, couleur du badge |
| `dossier.etape` *(nouveau)* | Étape de suivi (1 à 5) | Frise (évite que le site recalcule) |
| `dossier.rendezVous` | Libellé du créneau réservé, sinon `null` | Encadré RDV |
| `dossier.creneaux[]` | Créneaux : `id` (rec…), `libelle` (Libellé), `duree` (Durée (min)) — seulement si Peut réserver = « Oui », Disponibilité = « Libre » et même offre | Choix du créneau |
| `dossier.piecesManquantes` *(nouveau, facultatif)* | déduit du Motif : `["CV"]`, `["Lettre"]` ou `[]` | Message « il manque… » |

Jamais renvoyés : téléphone, ville, motivation, présélection (« Prioritaire », « À vérifier »), motif, score, détail du score, mobilité, note interne, recruteur.
**Règle (décision 01/12) : aucun commentaire ni avis du recruteur n'apparaît dans l'espace candidat.** Le candidat voit seulement son statut, son étape, son rendez-vous et, si besoin, la liste factuelle des pièces manquantes (« Il manque : CV »).

### W4 `reservation` — réserver un créneau (tables Entretiens, Candidatures, Journal)

| JSON (site) | Champ Airtable | Règle vérifiée par Make |
|---|---|---|
| `numeroDossier` + `email` | N° dossier + E-mail candidat | dossier trouvé, sinon `INTROUVABLE` |
| — | Peut réserver | doit valoir « Oui », sinon `NON_INVITE` |
| `creneauId` | Créneaux (ID `rec…`) → Disponibilité, Offre | « Libre » ET même offre que le dossier, sinon `CRENEAU_PRIS` |
| — (créé) | Entretiens : Candidature, Créneau, Statut entretien = `Confirmé` | M |
| — (mis à jour) | Candidatures : Statut = `Rendez-vous confirmé` | M |
| réponse `rendezVous` | Libellé du créneau | Frise + e-mail |

Valeurs de « Statut entretien » : `Confirmé` (M, à la réservation) · `Annulé` · `Réalisé` (R ou manager terrain). « Compte rendu » : rempli par le manager terrain (voir §3).

### W5 `chatbot` — voir §4.

### W6 `complement` — compléter un dossier « Incomplet » *(décision 01/12)*

Le candidat ajoute la pièce manquante depuis « Mon suivi » (N° + e-mail), dans les 8 jours.

| JSON (site) | Champ Airtable | Règle |
|---|---|---|
| `numeroDossier` + `email` | N° dossier + E-mail candidat | dossier trouvé, sinon `INTROUVABLE` |
| `cv` et/ou `lettre` | CV / Lettre de motivation | seulement les pièces qui manquent ; PDF, 2 Mo au total |
| — | Présélection = `Incomplet` | sinon `RIEN_A_COMPLETER` |
| — | Date limite de complément *(formule `DATEADD({Date de candidature}, 8, 'days')`, créée en E02)* | dépassée → `DELAI_DEPASSE` |

Après dépôt, Make **recalcule une seule fois** Présélection, Motif, Score et Détail du score (exception à la règle « figée » : le dossier n'était pas complet), écrit `Présélection calculée` dans le Journal, et le dossier entre dans la file « À traiter ».
Sans complément au bout de 8 jours, **S6** supprime la candidature, ses pièces jointes et le candidat s'il n'a pas d'autre candidature, et écrit une ligne Journal `Purge RGPD` avec le N° de dossier dans le Détail.

---

## 2. Matrice des statuts

Le site doit utiliser **ces 7 libellés exacts** (tiret long « – » dans « Clôturé – … »). La frise du candidat a 5 étapes, données par le champ « Étape de suivi ».

| Statut Airtable (exact) | Qui le déclenche | E-mail au candidat (objet + 2 lignes) | Frise vue par le candidat | Ligne Journal (Événement · Acteur) |
|---|---|---|---|---|
| **Candidature envoyée** | Make (W2), à la création du dossier — état de passage de quelques secondes | Aucun. S'il reste plus de 10 min : alerte interne au responsable (« Panne W2 »). | Étape 1 « Dossier reçu » grisée : « Votre dossier est en cours d'enregistrement. » | `Erreur` · Make (seulement si W2 échoue) |
| **Dossier reçu** | Make (W2), après dépôt des pièces et copie de la présélection | **Objet : Magic Talents – Candidature DLP-0011 bien reçue** · « Bonjour Inès, nous avons bien reçu votre candidature au poste Serveur / Serveuse. » · « Suivez votre dossier dans « Mon suivi » avec ce numéro et votre adresse e-mail. » **Si Incomplet, e-mail à la place : Objet : Candidature DLP-0011 – une pièce manque** · « Bonjour Inès, votre candidature est enregistrée mais il manque : CV (PDF, 2 Mo au total). » · « Ajoutez-le dans « Mon suivi » avant le 09/12/2026 ; sans mise à jour sous 8 jours, la candidature sera supprimée. » | Étape 1 ✓ « Dossier reçu » | `Candidature reçue` · Make, puis `Présélection calculée` · Make (Détail = motif) |
| **CV en cours d'étude** | Recruteur, bouton « CV lu » | **Objet : Votre CV est entre les mains de l'équipe** · « Bonjour Inès, une personne de l'équipe recrutement vient de lire votre CV. » · « Vous recevrez une réponse par e-mail ; vous pouvez suivre l'avancement dans « Mon suivi ». » | Étape 2 ✓ « CV en cours d'étude » | `CV lu` · Recruteur |
| **Entretien proposé** | Recruteur, bouton « Inviter » | **Objet : Invitation à un entretien – Serveur / Serveuse** · « Bonjour Inès, nous souhaitons vous rencontrer. » · « Choisissez votre créneau dans « Mon suivi » (DLP-0005 + votre e-mail) ; les places sont limitées. » | Étape 3 ✓ + liste des créneaux libres | `Invitation envoyée` · Recruteur |
| **Rendez-vous confirmé** | Candidat (W4), en réservant | **Objet : Entretien confirmé le 09/12/2026 à 10:00** · « Bonjour Inès, votre entretien (Visio, 30 min) est confirmé. » · « Un empêchement ? Répondez à cet e-mail pour prévenir l'équipe. » **+ e-mail au recruteur** : « Nouveau rendez-vous DLP-0005 – 09/12 à 10:00 » | Étape 4 ✓ + encadré du rendez-vous | `Créneau réservé` · Candidat |
| **Clôturé – Retenu** | Recruteur, « Clôturer » → « Retenu » + confirmation | **Objet : Bonne nouvelle pour votre candidature** · « Bonjour Hugo, votre candidature au poste Opérateur attractions est retenue. » · « L'équipe vous contacte sous peu pour la suite (contrat, date d'arrivée). » | Étape 5 ✓ « Décision : candidature retenue » | `Clôture – Retenu` · Recruteur |
| **Clôturé – Non retenu** | Recruteur, « Clôturer » → « Non retenu » + confirmation | **Objet : Réponse à votre candidature – Serveur / Serveuse** · « Bonjour Lucas, nous ne pouvons pas donner une suite favorable à votre candidature cette fois-ci. » · « Vos données sont conservées 12 mois puis supprimées ; vous pouvez demander leur suppression avant. » | Étape 5 ✓ « Décision : le processus est terminé » | `Clôture – Non retenu` · Recruteur |

Règles qui découlent du tableau :
- Dans la colonne « Ligne Journal », « Make » est un raccourci : la valeur exacte du champ Acteur est **`Make (automatique)`** (les deux autres : `Candidat`, `Recruteur`). *Pourquoi : Make doit écrire un choix qui existe déjà, sinon Airtable refuse ou crée un doublon.*
- Chaque changement de statut écrit **aussi** une ligne `E-mail envoyé` (Make) quand l'e-mail part, et `Statut modifié` avec Ancien statut / Nouveau statut. *Pourquoi : le Journal prouve au jury qui a fait quoi et quand.*
- **Une décision (CV lu, invitation, clôture) n'est jamais déclenchée par Make ni par l'IA.** Make envoie l'e-mail après le clic humain.
- Le recruteur ne peut pas sauter à « Rendez-vous confirmé » : c'est le candidat qui réserve.
- Pendant la démo, les e-mails partent vers des adresses `@example.com` ou une boîte de test ; aucun envoi réel sans ton accord.

---

## 3. Matrice des droits

L = lire · É = écrire (créer ou modifier) · — = rien. « Via » indique par où passe l'accès.

| Table | Candidat (via le site → Make) | Recruteur (Interface, ses familles) | Responsable (Interface) | Manager terrain | Make (jeton limité à la base) |
|---|---|---|---|---|---|
| Offres | L (offres « Ouverte », champs publics) | L + É (offres de ses familles) | L + É (toutes) | — | L |
| Candidats | É à la création ; L de **son** prénom seulement | L (candidats de ses familles) | L | — | L + É (création, dernier contact, purge S6) |
| Candidatures | É à la création ; L de **son** dossier (statut, étape, RDV) | L + É : Statut, Note interne, Recruteur assigné (ses familles) | L + É (toutes) | — | L + É (création, statut, présélection figée) |
| Recruteurs | — | L (lui-même) | L + É | — | L (e-mails, familles) |
| Créneaux | L (créneaux libres de son offre, libellé) | L + É (ses créneaux) | L + É | L (ses entretiens, par e-mail) | L |
| Entretiens | É via W4 (réserver) | L + É (statut entretien) | L + É | É : Compte rendu (formulaire) | L + É (création W4) |
| Journal | — | L (ses dossiers) | L | — | É (création seulement, jamais de modification) |
| FAQ | L via le chatbot (lignes « Active ») | L | L + É | — | L |

Pourquoi ces choix (une phrase chacun) :
- **Candidat** : il n'a aucun compte Airtable ; tout passe par Make, qui ne renvoie que son dossier trouvé avec N° + e-mail, d'où « son seul dossier ».
- **Recruteur** : il ne voit que l'Interface, filtrée sur ses « Familles suivies », jamais la base brute, pour respecter le besoin d'en connaître.
- **Responsable** : il voit tout pour piloter et répondre de la conformité, mais il ne modifie pas le Journal, qui doit rester une preuve.
- **Manager terrain** : il reçoit l'e-mail de rendez-vous et ne remplit qu'un formulaire de compte rendu, car il n'a pas besoin du reste des dossiers.
- **Make** : un seul jeton Airtable limité à cette base, stocké dans Make et jamais dans le site, qui ne fait que ce que les scénarios prévoient.
- **Journal** : écrit seulement par Make, en ajout ; une ligne fausse se corrige par une nouvelle ligne, jamais en effaçant.

Limite à dire au jury : sur le plan gratuit, le filtre « ses familles » se fait par une page d'Interface par famille (ou un filtre sur l'utilisateur connecté si le plan le permet — à vérifier en E11). Dans la démo, Claire, Julien et Sonia sont joués par le même compte.

---

## 4. Contrat des webhooks (W1 à W6) — version 2

Règles communes
- Le site envoie `POST` en JSON : `{ "action": "<service>", ... }`. Make répond avec le module **Webhook response** : statut 200, en-têtes `Content-Type: application/json` et `Access-Control-Allow-Origin: *`.
- Réponse : `{ "ok": true, ... }` ou `{ "ok": false, "code": "...", "message": "..." }`. Le site n'affiche jamais `message` tel quel : il traduit `code` en phrase pour le candidat (fonction `messageErreur`).
- Délai max côté site : 12 s (20 s pour W2 à cause du CV — à régler en E03).
- **Codes communs** à tous les services :

| Code | Sens | Message vu par le candidat |
|---|---|---|
| `INVALIDE` *(nouveau)* | champ manquant ou mauvais format (Make revérifie tout) | « Une information est incomplète. Vérifiez le formulaire. » |
| `TROP_ESSAIS` *(nouveau)* | plus de 5 essais en 1 h pour le même e-mail (W3, W4) | « Trop d'essais. Réessayez dans une heure. » |
| `INDISPONIBLE` | erreur dans Make (route d'erreur) | « Service momentanément indisponible… vos réponses sont conservées. » |
| `DELAI`, `RESEAU`, `REPONSE` | produits par le site lui-même (pas par Make) | messages existants |

| Service | Le site envoie | Make répond si `ok` | Codes d'échec propres |
|---|---|---|---|
| **W1** `offres` | rien | `offres: [{ id, ref, intitule, famille, contrat, lieu, heures, datePublication, resume, missions, profil, etapes, salaire, horaires, logement, exigences: { disponibilites, francais, anglais, prerequis, libellePrerequis, lettreObligatoire } }]` | — |
| **W2** `candidature` | `offreId, offreRef, prenom, nom, email, telephone, ville, disponibilites[], dateDebut, francais, anglais, autresLangues, prerequis, mobilite, motivation, consentement, source: "Portail web", cv: { nom, type, taille, contenu }, lettre: {…} ou null` | `numeroDossier: "DLP-0011"`, `piecesManquantes: []` | `DOUBLON` (même e-mail + même offre, dossier non clôturé) · `OFFRE_FERMEE` · `FICHIER_TYPE` (pas un PDF) · `FICHIER_TROP_LOURD` (> 2 Mo) · `CONSENTEMENT` |
| **W3** `suivi` | `numeroDossier, email` | `dossier: { numero, prenom, intitule, statut, etape, rendezVous, creneaux: [{ id, libelle, duree }], piecesManquantes }` | `INTROUVABLE` |
| **W4** `reservation` | `numeroDossier, email, creneauId` | `rendezVous: "09/12/2026 à 10:00 – Visio"` | `INTROUVABLE` · `NON_INVITE` · `CRENEAU_PRIS` |
| **W6** `complement` *(nouveau)* | `numeroDossier, email, cv: {…} ou null, lettre: {…} ou null` | `piecesManquantes: []`, `statut` | `INTROUVABLE` · `RIEN_A_COMPLETER` · `DELAI_DEPASSE` · `FICHIER_TYPE` · `FICHIER_TROP_LOURD` |
| **W5** `chatbot` *(nouveau)* | `question` (1 à 500 caractères), `offreRef` (ou `null`), `historique: [{ role, texte }]` (4 derniers messages au plus) | `reponse` (texte), `sources: [{ type: "FAQ" \| "Offre", titre, ref }]`, `mode: "ia" \| "simplifie"`, `refus: true/false`, `versHumain: true/false` | `QUESTION_VIDE` · `QUESTION_TROP_LONGUE` |

Précisions W5 (chatbot)
- Make lit la FAQ (lignes « Active ») et, si `offreRef` est donné, la fiche de l'offre ; l'IA ne répond qu'avec ces textes et cite la source (champ **Source** de la FAQ, ou « Fiche OFF-RES-01 »).
- Une demande discriminatoire n'est **pas une erreur** : `ok: true, refus: true`, avec un refus poli, le rappel de la règle et `versHumain: true`. *Pourquoi : le site doit afficher la réponse du chatbot, pas un message de panne.*
- Si le module IA échoue, la route d'erreur de Make cherche par **Mots-clés** dans la FAQ et répond avec `mode: "simplifie"`. Si Make lui-même est en panne (`?panne=1`), le site affiche « Le chatbot est indisponible, écrivez à l'équipe » avec le bouton « Parler à une personne ».
- Pas de salaire, de contrat ni d'avantage qui ne figure pas dans la fiche ; « Fourchette de salaire affichée » vide → « Cette information n'est pas dans la fiche, l'équipe recrutement pourra vous répondre. »
- Aucune donnée personnelle envoyée au chatbot (ni e-mail, ni numéro de dossier).

Ordre des étapes de W2 (important pour éviter la panne DLP-0009)
1. Vérifier les champs, le consentement, le type et la taille des fichiers → sinon `INVALIDE` / `FICHIER_…`.
2. Chercher un doublon (même e-mail + même offre, non clôturé) → `DOUBLON`.
3. Créer ou mettre à jour le Candidat (recherche par e-mail ; « Date du dernier contact » = aujourd'hui).
4. Créer la Candidature (Statut = `Candidature envoyée`, déclarations, Source).
5. **Déposer le CV puis la lettre** (§5).
6. Relire la candidature, puis **copier** Présélection (règles) → Présélection, Motif (règles) → Motif de présélection, Score (règles) → Score et Détail du score (règles) → Détail du score ; Statut = `Dossier reçu`.
7. Journal : `Candidature reçue` + `Présélection calculée`.
8. Répondre au site (`numeroDossier`), puis envoyer l'e-mail d'accusé de réception et écrire `E-mail envoyé`.
Route d'erreur : ligne `Erreur` dans le Journal + réponse `INDISPONIBLE`. Le dossier reste en `Candidature envoyée` et apparaît dans la vue « Panne W2 ».
*Pourquoi l'étape 6 vient après l'étape 5 : si on copie la présélection avant que le CV soit déposé, la formule voit « CV manquant » et fige « Incomplet » pour toujours.*

---

## 5. Transport du CV (site → Make → Airtable)

Vérifié le 01/12 dans Make (application Airtable v3) :
- **« Create a record » / « Update a record »** : un champ pièce jointe se remplit avec une **URL publique** (Airtable télécharge le fichier à cette adresse).
- **« Upload an attachment »** (`airtable:uploadAnAttachment`) : **envoi direct du contenu du fichier** dans un champ pièce jointe d'une ligne existante. Paramètres : ID de ligne, champ, nom du fichier, données, type (PDF accepté). **Limite : 5 Mo par fichier.**

| | Option A — fichier dans le JSON, envoi direct (**choisie**) | Option B — URL publique |
|---|---|---|
| Comment | Le site lit le PDF et l'envoie en base64 dans `cv.contenu` ; Make le convertit (`toBinary(…; "base64")`) et utilise « Upload an attachment » | Le fichier est d'abord déposé sur un stockage en ligne (Drive…) pour obtenir un lien public, puis « Create a record » avec ce lien |
| Points forts | Un seul appel, aucun service en plus, aucune clé dans le site, le CV n'est jamais public | Le module de création suffit |
| Points faibles | Fichier ~33 % plus gros (2 Mo → 2,7 Mo) ; il faut créer la ligne avant le dépôt | Un service et une connexion en plus, CV exposé par un lien public (RGPD), purge à faire à deux endroits |

**Choix : option A.** *Phrase pour le jury : « le CV voyage une seule fois, du navigateur à Make puis à Airtable, sans jamais être publié en ligne ni passer par un autre service. »*

Format de l'objet fichier :
```json
"cv": { "nom": "CV_Ines_Diallo.pdf", "type": "application/pdf", "taille": 184320, "contenu": "JVBERi0xLjQK…" }
```
Contrôles en double (le site pour le confort, Make pour la sécurité) :
- type `application/pdf` ET contenu qui commence par `JVBERi` (c'est « %PDF » en base64) ;
- **2 Mo au total pour CV + lettre** *(décision 01/12)* = 2 097 152 octets, donc les deux `contenu` réunis ≤ 2 796 204 caractères ;
- nom de fichier nettoyé par Make : `CV_DLP-0011.pdf`, `Lettre_DLP-0011.pdf` (pas de nom ni prénom dans le nom du fichier).

Le message envoyé à Make ne dépasse donc jamais ~2,8 Mo. À tester quand même en E05 avec un vrai PDF de 2 Mo.

---

## 6. Écarts relevés et décision proposée

| N° | Écart | Décision proposée | Où corriger |
|---|---|---|---|
| A1 | Le site a 5 statuts (dont « Dossier clôturé »), Airtable en a 7 | Liste `STATUTS` du site = les 7 libellés du §2 ; frise lue sur `etape` | ✅ E03 (01/12) |
| A2 | Le formulaire n'envoie ni CV, ni lettre, ni français, ni disponibilités, ni prérequis ; anglais en 3 choix | Formulaire conforme au tableau W2 ; anglais et français en A1–C2 | ✅ E03 (01/12) |
| A4 | DLP-0005 : « Entretien proposé » dans le site, « CV en cours d'étude » dans Airtable ; CLAUDE.md dit qu'il peut réserver | Airtable fait foi : seul **DLP-0002** peut réserver ; DLP-0005 sert à la démo « Inviter » ; recopier les données de démo d'Airtable dans le site ; DLP-0006 = « Clôturé – Non retenu », DLP-0010 = « Clôturé – Retenu » | ✅ E02 / E03 (01/12) + CLAUDE.md |
| A6 | « Expérience » sans colonne ; « Délai de disponibilité (ancien) » inutilisé | Retirer les deux (§1) | ✅ E03 / E02 (01/12) |
| N1 *(nouveau)* | Le site envoie `source: "Portail candidat"`, Airtable n'accepte que `Portail web` / `Saisie manuelle` | Le site envoie `Portail web` ; Make ne crée jamais de nouvelle valeur (option « Smart links » désactivée) | ✅ site E03 (01/12) ; Make à régler en E04+ |
| N2 *(nouveau)* | Le site affiche `heures` (35 h) mais Airtable n'a pas ce champ | Créer « Heures par semaine » (nombre) dans Offres | ✅ E02 (01/12), rempli à 35 |
| N3 *(nouveau)* | La formule « Étape de suivi » garde le statut disparu « Dossier clôturé » | Retirer la ligne morte | ✅ E02 (01/12) |
| N4 *(E02)* | Ce dictionnaire écrivait « Make » comme Acteur du Journal ; la valeur exacte dans Airtable est `Make (automatique)` | Make écrit toujours `Make (automatique)` (pas de nouveau choix) | ✅ dictionnaire corrigé (01/12) ; à respecter en E04+ |

---

## 7. Décisions du 01/12 (Nadine)

| Question | Décision | Conséquence |
|---|---|---|
| Dossier « Incomplet » | E-mail automatique : la pièce manquante, comment la corriger dans « Mon suivi », suppression sans mise à jour sous 8 jours | Nouveau service W6 `complement`, champ « Date limite de complément » (E02), règle ajoutée à S6, phrase dans la page « Vos données » |
| Déclenchement de S5 | Réduire le délai pour la soutenance | En gratuit, Make ne descend pas sous 15 min : pour la démo, lancement manuel (« Run once ») ou bouton qui appelle un webhook. À régler en E09 |
| Ce que voit le candidat | Aucun commentaire ni avis recruteur dans l'espace candidat | Ni présélection, ni motif, ni note : seulement « Il manque : … » |
| Ville | Obligatoire | Le recruteur aborde la mobilité et le logement en entretien ; jamais utilisée par le filtre |
| Taille des fichiers | 2 Mo au total (CV + lettre) | Contrôle dans le site et dans Make |
| Dossiers de démo du scénario B | DLP-0007 (Chloé) → « CV lu » · DLP-0005 (Inès) reste « CV en cours d'étude » → « Inviter » · DLP-0002 (Karim) → réservation | CLAUDE.md corrigé le 01/12 (E02) ; `DEMO_DOSSIERS` du site à aligner en E03 |
| Dossier « Incomplet » pour la démo (E02) | DLP-0001 (Léa) garde sa date : limite de complément le 08/12 à 14 h 35, donc **délai dépassé** pendant ou juste après la soutenance. Un **nouveau dossier Incomplet** sera créé le **07/12 au soir** (limite 15/12) pour montrer le complément W6 | À faire le 07/12 ; S6 ne doit pas tourner sur DLP-0001 avant la démo si on veut le montrer |

Point de vigilance pour le jury : la suppression après 8 jours n'est pas une décision sur le profil, c'est le nettoyage d'un dossier jamais terminé, annoncé par e-mail et dans « Vos données ». Elle se dit ainsi : « le filtre ne refuse jamais ; un dossier jamais complété est supprimé, comme annoncé au candidat ».

---

## 8. Score de priorité et mobilité *(v1.3, décision du 01/12)*

### 8.1 Le score de priorité : un ordre de lecture, pas une note

Il sert **uniquement à choisir dans quel ordre le recruteur lit les dossiers**. Il ne refuse personne, ne fait sortir aucun dossier de la file et n'est jamais montré au candidat.
Il est calculé par une **formule Airtable visible** (aucune IA), à partir des **seules exigences de l'offre** et des déclarations du candidat.

| Critère (déclaré par le candidat) | Points | Si l'offre n'exige rien sur ce point |
|---|---|---|
| Disponibilités exigées cochées | 4 × (exigées cochées ÷ exigées) | 4 d'office |
| Français ≥ niveau minimum de l'offre (`Langue maternelle` compte comme C2) | 2 | 2 d'office |
| Anglais ≥ niveau minimum de l'offre | 2 | 2 d'office |
| Prérequis déclaré (« Prérequis rempli ») | 2 | 2 d'office |
| **Total** | **sur 10**, arrondi à 1 décimale | |

Règles :
- **Dossier Incomplet** (CV ou lettre obligatoire manquante) : pas de score (champ vide) ; il reste hors de la file « À traiter » jusqu'au complément (W6), qui recalcule aussi le score une fois.
- **Rien au-delà de l'exigence** : un anglais C1 ne rapporte pas plus qu'un B1 si l'offre demande B1. *On mesure l'adéquation au poste, pas le « meilleur profil ».*
- **Jamais dans le score** : ville ou distance, âge, expérience en années, texte de motivation, autres langues, ni aucun critère sensible.
- **Figé au dépôt**, comme la présélection : Make (W2) recopie « Score (règles) » dans « Score » et « Détail du score (règles) » dans « Détail du score ».
- **Détail du score** en une ligne lisible, ex. `8/10 : soirées non cochées` ou `10/10 : toutes les exigences déclarées remplies`.

Champs (table Candidatures) :
| Champ | Type | Rempli par |
|---|---|---|
| Score (règles) | formule, nombre 0–10 (vide si Incomplet) | F |
| Détail du score (règles) | formule, texte | F |
| Score | nombre, 1 décimale | M (copie figée) |
| Détail du score | texte | M (copie figée) |

**Tri de la file « À traiter »** : Présélection (Prioritaire, puis À vérifier) → Score (du plus haut au plus bas) → Date de candidature (la plus ancienne d'abord).
**Garde-fou « personne n'est oublié »** : tout dossier dont « Jours sans changement » dépasse 5 est signalé en tête de l'accueil recruteur, quel que soit son score.

Phrases pour le jury :
- « Le score range la file, il ne trie pas les gens : chaque dossier est lu par une personne. » (RGPD : pas de décision entièrement automatisée.)
- « Ce sont des règles fixées par un humain et visibles dans Airtable, pas une IA : l'outil reste explicable. » (L'AI Act classe le tri de candidatures parmi les usages à haut risque.)
- « Le candidat est informé de la méthode dans la page « Vos données ». » (Obligation d'informer le candidat des méthodes d'aide au recrutement, article L1221-8 du Code du travail.)
- À valider avec un responsable RH : les exigences « Soirées » et « Week-ends » doivent être réellement imposées par le poste, car elles peuvent pénaliser indirectement des parents.

### 8.2 La mobilité : une information pour l'entretien, jamais un critère

Le lieu de résidence est un **critère de discrimination interdit** : la ville n'entre ni dans le filtre ni dans le score. Le vrai sujet pour le poste est la capacité à être présent aux horaires.

- **Offre** : deux champs affichés avant de postuler, `Horaires affichés` et `Logement proposé` (`Oui` / `Non`). Le candidat qui habite loin le sait avant de postuler ; le chatbot répond à partir de ces champs.
- **Formulaire** : question obligatoire « Pouvez-vous vous rendre sur le site aux horaires indiqués ? » → `Oui` · `Oui, si je trouve un logement` · `Je ne sais pas encore` (champ « Mobilité déclarée »).
- **Recruteur** : formule « Mobilité à aborder » = `Oui` si la réponse n'est pas `Oui`. Elle affiche le repère « Mobilité à aborder en entretien » dans la fiche dossier. **Le dossier garde sa place dans la file.**
- **Ville** : reste obligatoire, pour préparer l'entretien (transport, logement), jamais calculée.

### 8.3 Où c'est mis en place

| Tâche | Ce qui change |
|---|---|
| E02b (Claude) | Champs Offres (Horaires affichés, Logement proposé) et Candidatures (Mobilité déclarée, Mobilité à aborder, Score (règles), Détail du score (règles), Score, Détail du score) ; données de démo complétées |
| E03b (Claude Code) | Question de mobilité dans le formulaire existant, champ `mobilite` envoyé ; horaires et logement affichés sur l'offre ; données de démo du site alignées |
| E04 (W1) | `horaires` et `logement` renvoyés au site |
| E05 (W2) | `mobilite` enregistrée ; Score et Détail du score recopiés (figés) |
| E06 | Paragraphe « Comment votre dossier est lu » dans « Vos données » |
| E08 | File triée par Présélection → Score → date ; score + détail et repère mobilité dans la fiche |
| E13 | Le chatbot répond sur les horaires et le logement à partir de la fiche |

