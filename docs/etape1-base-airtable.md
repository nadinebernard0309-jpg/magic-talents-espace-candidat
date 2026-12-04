# Étape 1 — Base Airtable (créée le 30/11, mise à niveau le 01/12 en E02, E02b puis E02c)

Base : **Projet 5 – Portail recrutement (fictif)** — `appCTd4S5kavBeZUu` (workspace « My First Workspace »)
Référence des noms et des valeurs : `docs/dictionnaire-donnees.md` (v1.4 : §8 pour le score et la mobilité, §9 pour les décisions après le cours du 01/12). **Airtable fait foi** : si le site ou Make dit autre chose, on corrige le site ou Make.
Chaque champ de la base a une description en français (survoler le nom du champ dans Airtable).

## Tables et rôle
| Table | Rôle | Champ principal | Liens |
|---|---|---|---|
| Offres | Offres + **exigences utilisées par le filtre** + heures par semaine | Intitulé | Candidatures, Créneaux |
| Candidats | Personnes (identité, contact, ville) + **dates RGPD** | Nom complet | Candidatures |
| Candidatures | Le dossier : 1 candidat × 1 offre, **CV** (plus de lettre depuis E02c), déclarations, **présélection**, date limite de complément | ID (auto) → **N° dossier** DLP-0001 | Candidat, Offre, Recruteur assigné, Entretiens, Journal |
| Recruteurs | Équipe recrutement fictive | Nom | Candidatures, Créneaux |
| Créneaux | Créneaux d'entretien proposés | Début (date-heure) | Recruteur, Offre, Entretiens |
| Entretiens | Réservation = 1 candidature × 1 créneau | ID (auto) | Candidature, Créneau |
| Journal | Historique des événements (écrit seulement par Make, en ajout) | ID (auto) | Candidature |
| FAQ | Base de connaissances du chatbot | Question | — |

## Statuts (champ Statut, table Candidatures)
Candidature envoyée → Dossier reçu (Make) → **CV en cours d'étude** (recruteur, « CV lu ») → Entretien proposé (recruteur) → Rendez-vous confirmé (candidat) → **Clôturé – Retenu** / **Clôturé – Non retenu** (recruteur uniquement).
- **Étape de suivi** (formule) → frise de Mon suivi : 1 Dossier reçu (et Candidature envoyée) · 2 CV en cours d'étude · 3 Entretien proposé · 4 Rendez-vous confirmé · 5 Décision. *E02 : ligne morte « Dossier clôturé » retirée de la formule (ce statut n'existe plus).*
- **Peut réserver** = « Oui » seulement si Statut = Entretien proposé.

## Changements E02 (01/12)
| Changement | Pourquoi |
|---|---|
| **Offres → « Heures par semaine »** (nombre entier), 35 pour les 3 offres | Le site affichait « 35 h » écrit en dur ; la valeur doit venir d'Airtable, qui fait foi. |
| **Candidatures → « Date limite de complément »** = `DATEADD({Date de candidature}, 8, 'days')` | W6 (complément) et S6 (purge) appliquent la règle des 8 jours annoncée au candidat. |
| Formule **Étape de suivi** nettoyée | La ligne « Dossier clôturé » ne servait plus à rien. |
| **Descriptions en français** sur tous les champs (79 ajoutées) | Chaque champ s'explique au jury en survolant son nom. |
| Acteur du Journal : Make écrit **`Make (automatique)`** (valeur exacte) | Éviter qu'Airtable refuse la valeur ou crée un doublon. |
| « Délai de disponibilité (ancien) » **supprimé à la main** par Nadine (01/12) | Remplacé par « Date de début possible », plus utilisé par aucune formule. |

## Changements E02b (01/12) — score de priorité et mobilité
| Changement | Pourquoi |
|---|---|
| **Offres → « Horaires affichés »** (texte) et **« Logement proposé »** (Oui / Non), remplis pour les 3 offres (logement = Non) | Le candidat qui habite loin connaît les horaires et l'absence de logement avant de postuler ; le chatbot répond à partir de ces champs, sans rien inventer. |
| **Candidatures → « Mobilité déclarée »** (Oui · Oui, si je trouve un logement · Je ne sais pas encore) | On demande ce qui compte pour le poste (être présent aux horaires), pas la ville : le lieu de résidence est un critère de discrimination interdit. |
| **Candidatures → « Mobilité à aborder »** (formule : « Oui » si la réponse n'est pas « Oui ») | Repère pour préparer l'entretien ; le dossier garde sa place dans la file, ce n'est ni un filtre ni un point du score. |
| 4 colonnes techniques **Pts disponibilités / Pts français / Pts anglais / Pts prérequis (calcul)** | Une colonne par ligne de la grille du §8.1 : chaque point se vérifie séparément, la formule finale reste courte et explicable. Masquées des vues de travail. |
| **Score (règles)** (formule, 0 à 10, vide si Incomplet) et **Détail du score (règles)** (formule, une ligne) | Calcul en direct, visible dans Airtable, sans IA, à partir des seules exigences de l'offre (réutilise les colonnes Exig. … (offre)). |
| **Score** (nombre, 1 décimale) et **Détail du score** (texte) | Valeurs figées que Make (W2) recopiera au dépôt, comme la présélection : le classement d'un dossier ne bouge plus si l'offre change ensuite. |
| Vue **« Candidatures _ A traiter »** : tri Présélection → Score décroissant → Date de candidature ; colonnes Score, Détail du score, Mobilité à aborder, Mobilité déclarée affichées en tête | Le recruteur lit d'abord les dossiers qui correspondent le plus aux exigences, puis les plus anciens à égalité. |
| Colonnes Pts … et Exig. … masquées dans « Relances » et « Complément expiré » | Le connecteur les y avait affichées automatiquement ; ce sont des colonnes de calcul, pas de travail. |

### Grille du score (§8.1, rappel)
| Critère déclaré | Points | Si l'offre n'exige rien |
|---|---|---|
| Disponibilités exigées cochées | 4 × (cochées ÷ exigées) | 4 |
| Français ≥ minimum (Langue maternelle = C2) | 2 | 2 |
| Anglais ≥ minimum | 2 | 2 |
| Prérequis déclaré | 2 | 2 |
Rien au-delà de l'exigence ; jamais la ville, l'âge, la motivation ni les autres langues.

### Vérification du 01/12 (10 dossiers de démo)
| N° dossier | Présélection | Score attendu (à la main) | Score obtenu | Détail obtenu |
|---|---|---|---|---|
| DLP-0001 | Incomplet | vide | vide | vide |
| DLP-0002 | Prioritaire | 4+2+2+2 = 10 | 10 | 10/10 : toutes les exigences déclarées remplies |
| DLP-0003 | Prioritaire | 10 | 10 | idem |
| DLP-0004 | À vérifier | 4+2+0+0 = 6 | 6 | 6/10 : anglais A1 (A2 demandé) ; prérequis non déclaré |
| DLP-0005 | Prioritaire | 10 | 10 | idem 10/10 |
| DLP-0006 | À vérifier | 4×½ + 2+2+2 = 8 | 8 | 8/10 : soirées non cochées |
| DLP-0007 | Prioritaire | 10 | 10 | idem 10/10 |
| DLP-0008 | Prioritaire | 10 | 10 | idem 10/10 |
| DLP-0009 | Incomplet | vide | vide | vide |
| DLP-0010 | Prioritaire | 10 | 10 | idem 10/10 |
Tout correspond du premier coup. Aucun dossier de démo ne donne de décimale (aucune offre n'exige 3 disponibilités).

## Changements E02c (01/12) — suites du cours du 01/12 (§9)
| Changement | Pourquoi |
|---|---|
| **Lettre retirée des formules** « Motif (règles) » et « Présélection (règles) » : Incomplet = CV manquant, et rien d'autre. « Score (règles) » n'avait rien à changer (il lit seulement « Présélection (règles) ») | Décision du cours : la lettre ajoute une tâche au recruteur sans aider la décision ; le message de motivation court suffit. |
| « Exig. lettre (offre) » (Candidatures) puis « Lettre obligatoire » (Offres) **supprimés à la main par Nadine** (01/12), dans cet ordre | Plus personne ne les lisait ; un champ inutile aurait fait croire au jury que la règle existait encore. La colonne de calcul dépendait de « Lettre obligatoire », d'où l'ordre. |
| « Lettre de motivation » (Candidatures) **gardé et masqué** des vues | Il contient les lettres fictives de DLP-0002, 0005 et 0007 et une suppression ne s'annule pas ; à supprimer après la soutenance avec les données de test. |
| **Candidatures → « Motif de refus communiqué »** (liste : Disponibilités · Langues · Prérequis · Autres profils plus proches · Sans motif communiqué) | Le refus devient personnalisé, mais c'est **le recruteur qui choisit** le motif : la vraie raison, jamais une raison déduite par la machine. |
| **Candidatures → « Motif de refus suggéré »** (formule lue dans « Détail du score » figé) : Disponibilités si une disponibilité manque, sinon Langues, sinon Prérequis, sinon « Autres profils plus proches » | Aide le recruteur à aller vite, sans IA et sans lire le CV ; ce n'est qu'une suggestion. |
| DLP-0006 (Lucas, Clôturé – Non retenu) : Motif de refus communiqué = **Disponibilités** (suggestion : Disponibilités, « soirées non cochées ») | Dossier de démo pour montrer le refus personnalisé (e-mail en E09). |
| **Candidatures → « Moins de 24 h »** (formule : « Oui » si Date de candidature il y a moins de 1 440 minutes) | « Dans les dernières 24 heures » à l'heure près ; le filtre « date » d'Airtable compte en jours calendaires. Sert aussi au compteur de l'accueil recruteur (E08). |
| Vue **« Candidatures _ Dernières 24 h »** (filtre Moins de 24 h = Oui, tri Date de candidature décroissant) | Le recruteur voit d'un coup d'œil ce qui vient d'arriver. Créée à la main par Nadine le 01/12 (`viwL5vMat8m5rebR8`), le connecteur ne crée pas de vue. |
| **FAQ** : « Puis-je modifier ma candidature ? » (Candidature) et « Est-ce que je suis recruté ? » (Suivi de dossier), Source « Fictive – projet pédagogique (fonctionnement du portail) », Active cochée | Réponses vérifiables pour deux questions du cours ; la 2ᵉ sert aussi au test « décision RH » du chatbot (E13). |
| **FAQ réécrites** : « Que signifient les statuts… » (les 7 libellés exacts, plus de « Dossier clôturé ») ; « Quel est le salaire du poste ? » et « Y a-t-il un logement ou des avantages ? » (l'assistant cite la fiche si l'information y figure, sinon renvoie vers l'équipe ; Source « Règle du projet (garde-fou IA) + fiche de l'offre ») | Une réponse de FAQ fausse serait répétée telle quelle par le chatbot, surtout en mode simplifié ; elles doivent suivre la base et la règle « rien d'inventé, tout ce qui est dans la fiche peut être cité ». |

### Vérification du 01/12 (E02c) : présélection avant / après le retrait de la lettre
| N° dossier | Lettre jointe | Présélection avant | Présélection après | Score avant → après | Motif de refus suggéré |
|---|---|---|---|---|---|
| DLP-0001 | non | Incomplet | Incomplet | vide → vide | Autres profils plus proches |
| DLP-0002 | oui | Prioritaire | Prioritaire | 10 → 10 | Autres profils plus proches |
| DLP-0003 | non | Prioritaire | Prioritaire | 10 → 10 | Autres profils plus proches |
| DLP-0004 | non | À vérifier | À vérifier | 6 → 6 | Langues |
| DLP-0005 | oui | Prioritaire | Prioritaire | 10 → 10 | Autres profils plus proches |
| DLP-0006 | non | À vérifier | À vérifier | 8 → 8 | **Disponibilités** (choisi : Disponibilités) |
| DLP-0007 | oui | Prioritaire | Prioritaire | 10 → 10 | Autres profils plus proches |
| DLP-0008 | non | Prioritaire | Prioritaire | 10 → 10 | Autres profils plus proches |
| DLP-0009 | non | Incomplet | Incomplet | vide → vide | Autres profils plus proches |
| DLP-0010 | non | Prioritaire | Prioritaire | 10 → 10 | Autres profils plus proches |
Aucun changement : aucune des 3 offres n'exigeait la lettre (« Exig. lettre (offre) » = 0 partout). Revérifié après les deux suppressions : mêmes présélections, mêmes scores. Le motif de refus suggéré n'a de sens que pour un dossier clôturé « Non retenu » ; il s'affiche sur tous les dossiers mais n'est utilisé qu'à la clôture.

## Premier filtre automatisé (trie, ne refuse jamais)
**Exigences par offre** (table Offres) : Disponibilités exigées · Niveau de français minimum · Niveau d'anglais minimum · Prérequis exigé + Libellé du prérequis · Fourchette de salaire affichée (vide pour l'instant).

| Offre | Heures | Disponibilités exigées | FR min | EN min | Prérequis |
|---|---|---|---|---|---|
| OFF-ACC-01 Opérateur attractions (CDD saisonnier) | 35 | Week-ends, Juillet-août | B2 | B1 | non |
| OFF-RES-01 Serveur / Serveuse (CDD) | 35 | Week-ends, Soirées | B1 | A2 | CAP restauration (ou équivalent) ou au moins 3 mois d'expérience |
| OFF-HOT-01 Employé(e) de service (CDI) | 35 | Week-ends | — | — | non |

**Déclarations du candidat** (table Candidatures) : CV (pièce jointe, PDF) · Message de motivation · Disponibilités · Date de début possible · Niveau de français (A1→C2 + Langue maternelle) · Niveau d'anglais (A1→C2) · Autres langues · Prérequis rempli.

**Règles** (formules en direct) :
- **Motif (règles)** : liste à puces des écarts ; sinon « Toutes les exigences de l'offre sont déclarées remplies. »
- **Présélection (règles)** : **Incomplet** si le CV manque, et rien d'autre (E02c) ; **À vérifier** si au moins un écart ; sinon **Prioritaire**.
- **Présélection** et **Motif de présélection** = valeurs **figées**, recopiées par Make (W2) au dépôt. Seule exception : W6 recalcule une fois après un complément.
- **Score (règles)** et **Détail du score (règles)** (E02b) : ordre de lecture sur 10, vide si Incomplet ; recopiés de la même façon dans **Score** et **Détail du score**. Le score range la file, il ne refuse personne.
- Aucun critère personnel ou sensible (photo, âge, sexe, nationalité, adresse précise, situation familiale).

## Dossier incomplet : règle des 8 jours
- **Date limite de complément** = Date de candidature + 8 jours (date et heure).
- Avant la limite : le candidat ajoute la pièce dans « Mon suivi » (W6).
- Après la limite : W6 répond `DELAI_DEPASSE` ; S6 supprime la candidature, ses pièces et le candidat s'il n'a pas d'autre dossier, puis écrit `Purge RGPD` dans le Journal.

## RGPD (table Candidats)
- **Date du dernier contact** (date) : mise à jour par Make (W2) à chaque candidature.
- **Date de purge prévue** = dernier contact + 12 mois · **À purger** = « Oui » si cette date est dépassée → filtre du scénario S6.
- Candidat de test **« Test Purge RGPD »** (test.purge@example.com, dernier contact 15/10/2025 → À purger = Oui), sans candidature liée.

## Journal — choix
**Événement** : Candidature reçue · Statut modifié · Invitation envoyée · Créneau réservé · E-mail envoyé · Erreur · Présélection calculée · CV lu · Clôture – Retenu · Clôture – Non retenu · Purge RGPD · Remise à zéro (démo) (E17, écrit seulement par R0 : repère de la répétition suivante).
**Acteur** : Candidat · Recruteur · Make (automatique).

## Données de démo — état de départ (vérifié le 01/12)
Les CV sont un PDF de test public du W3C (page vide), renommé CV_fictif_DLP-000X.pdf. Tous les dossiers sont datés du 30/11/2026 à 14 h 35 (heure de Paris), donc **date limite de complément = 08/12/2026 à 14 h 35** pour tous.

| Dossier | Candidat | Offre | Statut de départ | Présélection | Score | Mobilité déclarée | Sert à |
|---|---|---|---|---|---|---|---|
| DLP-0001 | Léa Moreau | ACC | Dossier reçu | **Incomplet** (CV manquant) | vide | Oui | Cas « délai de complément dépassé » (limite le 08/12, 14 h 35) |
| DLP-0002 | Karim Haddad | ACC | **Entretien proposé** | Prioritaire | 10 | Oui | **Scénario B : réservation** (karim.haddad@example.com) ; **seul dossier qui peut réserver** |
| DLP-0003 | Emma Rousseau | ACC | Rendez-vous confirmé | Prioritaire | 10 | Oui | Vue « Entretiens à venir » (créneau 09/12 16:00) |
| DLP-0004 | Thomas Nguyen | RES | Dossier reçu | **À vérifier** | 6 | Je ne sais pas encore | Montre que le filtre signale sans refuser (anglais A1 < A2, prérequis non déclaré) ; reste dans la file malgré son score |
| DLP-0005 | Inès Diallo | RES | **CV en cours d'étude** | Prioritaire | 10 | Oui | **Scénario B : clic « Inviter »** |
| DLP-0006 | Lucas Petit | RES | Clôturé – Non retenu | À vérifier | 8 | Oui | Étape 5 de la frise (non retenu) |
| DLP-0007 | Chloé Garcia | HOT | **Dossier reçu** | Prioritaire | 10 | **Oui, si je trouve un logement** | **Scénario B : clic « CV lu »** + repère « Mobilité à aborder en entretien » |
| DLP-0008 | Mehdi Benson | HOT | Rendez-vous confirmé | Prioritaire | 10 | Oui, si je trouve un logement | Vue « Entretiens à venir » (créneau 10/12 09:30) |
| DLP-0009 | Sarah Lambert | HOT | **Candidature envoyée** | *(vide)* | vide | Oui | **Panne W2** : ni CV ni présélection enregistrés |
| DLP-0010 | Hugo Fontaine | ACC | Clôturé – Retenu | Prioritaire | 10 | Oui | Étape 5 de la frise (retenu) |

Ordre de la file « À traiter » au départ : **DLP-0007** (Prioritaire, 10) → **DLP-0005** (Prioritaire, 10) → **DLP-0004** (À vérifier, 6). À score égal, la date départage ; ici les dossiers ont la même date, l'ordre entre 0007 et 0005 n'est donc pas garanti.

**À faire le 07/12 au soir** : créer un nouveau dossier « Incomplet » (sans CV) par le portail, pour montrer le complément W6 pendant la démo (sa limite sera le 15/12). DLP-0001 montrera alors le cas « délai dépassé ».

Créneaux libres (du 09 au 11/12) : 3 pour ACC (Karim), 3 pour RES (Inès après l'invitation), 2 pour HOT.
Le prochain dossier créé sera **DLP-0011**.

**Remise à zéro après chaque répétition** (E17) : Make → « P5 – R0 Remise à zéro de la démo » → **Exécuter une fois**. R0 remet le Statut **et** le Dernier statut notifié de départ des 10 dossiers protégés, supprime les entretiens de répétition (tous sauf n° 1 et n° 2), les dossiers et fiches de test en `@example.com` non protégés, recrée « Test Purge RGPD » si besoin, vide le compteur d'essais et retire du Journal les lignes écrites depuis la remise à zéro précédente (`scenarios-make.md` §6 sexies). Plan B à la main : DLP-0007 → Dossier reçu · DLP-0005 → CV en cours d'étude · DLP-0002 → Entretien proposé (les deux champs), entretien de la répétition en « Annulé ».
**Case « Dossier de démo (protégé) »** (Candidatures, `fldeAXSoCFhRappEa`, E17) : cochée sur DLP-0001 à DLP-0010. R0 ne supprime jamais un dossier coché. À cocher aussi sur le dossier Incomplet créé le 07/12.
Attention : chaque changement de statut remet « Jours sans changement » à 0 pour ce dossier.

## Vues
| Table | Vue | ID | Réglage |
|---|---|---|---|
| Offres | Offres ouvertes | `viwxoLMdSEbWxhwGm` | Statut offre = Ouverte — **utilisée par W1** |
| Candidatures | Candidatures _ A traiter | `viw6QpD3cLXIeahJv` | Statut ∈ {Dossier reçu, CV en cours d'étude} ET Présélection ≠ Incomplet ; tri **Présélection → Score décroissant → Date de candidature** (E02b) |
| Candidatures | Candidatures _ Dossiers incomplets | `viwMYaDPLi0kkKibU` | Présélection = Incomplet |
| Candidatures | Candidatures _ Entretiens à venir | `viw90RpLpYDedfSKW` | Statut = Rendez-vous confirmé |
| Candidatures | Candidatures _ Suivi par statut | `viwnUMIkWdloKxsiP` | Kanban sur Statut |
| Candidatures | Candidatures _ Panne W2 | `viw5Av5zjHlRPTLGw` | Statut = Candidature envoyée |
| Candidats | Candidats _ A purger | `viwfNob1E1SsoCPL5` | À purger = Oui — **utilisée par S6** |
| Créneaux | Créneaux _ créneaux Libres | `viwVJ0taECNAY9qjc` | Disponibilité = Libre |
| Créneaux | Créneaux _ calendrier | `viw6rMjac57P7Is7x` | Calendrier sur Début |
| Candidatures | **Candidatures _ Relances** | `viwNVO5OqlX08LWfR` | Statut ∈ {Dossier reçu, CV en cours d'étude, Entretien proposé} ET Jours sans changement > 5 ; tri Jours sans changement décroissant — dossiers où l'équipe doit agir |
| Candidatures | **Candidatures _ Complément expiré** | `viwFFPE2oAtII2EsZ` | Présélection = Incomplet ET Date limite de complément avant aujourd'hui ; tri Date limite croissant — **à utiliser par S6** |
| Candidatures | **Candidatures _ Dernières 24 h** | `viwL5vMat8m5rebR8` | Moins de 24 h = Oui ; tri Date de candidature décroissant (la plus récente d'abord) |
| FAQ | **FAQ _ Actives** | `viwzugq31H2lZ8K8v` | Active coché ; tri Catégorie — **à utiliser par W5** (chatbot) |
| Journal | **Journal _ Derniers événements** | `viwv2CF9PC8bBMNRW` | Tri Horodatage décroissant — preuve de chaque clic pendant la démo |

Ces 4 vues (et « Dernières 24 h » en E02c) ont été créées à la main par Nadine le 01/12 (le connecteur ne sait pas créer de vue) ; les tris de Relances et du Journal ont été remis en décroissant par le connecteur.
Note : « avant aujourd'hui » compare des dates sans l'heure, donc un dossier dont la limite tombe aujourd'hui n'apparaît que le lendemain dans « Complément expiré ».

## Limites connues
- « Moins de 24 h » utilise NOW() : Airtable le recalcule régulièrement, pas à la seconde. Un dossier peut rester quelques minutes de trop dans la vue « Dernières 24 h ». Les dossiers de démo (30/11) n'y apparaissent plus dès le 01/12 après-midi : la vue sera vide jusqu'au prochain dépôt.
- Date de candidature = date de création de la ligne (non modifiable) : les données de démo sont toutes datées du 30/11, d'où la limite de complément du 08/12 pour DLP-0001.
- Les formats d'affichage des dates calculées (« Date limite de complément », « Date de purge prévue ») ne se règlent pas par le connecteur : à passer en format européen à la main (onglet Formatage du champ).
- Le N° dossier est séquentiel : la sécurité repose sur la vérification combinée numéro + e-mail par Make.
- Les niveaux de langue, disponibilités et prérequis sont **déclaratifs** : le filtre se fie à la déclaration, un humain vérifie ensuite.
- Le connecteur ne règle pas le nombre de décimales affichées d'une formule : « Score (règles) » et « Pts disponibilités (calcul) » s'affichent sans décimale (6,7 apparaîtrait « 7 »). La valeur stockée est juste. **Réglé à la main par Nadine le 01/12** (Formatage → 1.0 sur les deux champs). Le champ figé « Score » est à 1 décimale depuis sa création.
- Remise à zéro après répétition : Score, Détail du score et Mobilité déclarée ne changent pas avec le statut, rien à remettre.
