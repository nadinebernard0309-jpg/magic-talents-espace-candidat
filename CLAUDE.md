# Projet 5 — Portail de recrutement « Magic Talents » (cas Disneyland Paris)

Projet individuel de Nadine Bernard, formation The Bridge. **Soutenance : mardi 8 décembre 2026, l'après-midi** (20 min de présentation et démo, puis questions).
Cas pédagogique **fictif et sans affiliation** : nom du portail « Magic Talents », bandeau « Projet pédagogique fictif – The Bridge, sans lien avec The Walt Disney Company » toujours visible, **aucun logo Disney** (ni image officielle).

## Charte graphique (espace candidat ET espace recruteur)
Inspirée de la page emplois.disneycareers.com (Disneyland Paris), relevée le 30/11. Détail et CSS complet : `claude/charte-graphique-disneyland-careers.md` dans le Projet claude.ai.
- Couleurs : violet boutons `#634198`, prune `#842869`, lavande `#B89CDC`, menthe `#E6F9F7`, brun `#312523`, texte `#333333`, titres `#555555`, gris clair `#D3D3D3`, blanc `#FFFFFF`.
- Polices gratuites (Google Fonts) à la place des polices Disney payantes : **Lilita One** (grand titre, chiffres-clés), **Nunito 800** (titres de section), **Montserrat** (texte, menus, boutons).
- Titres et boutons en MAJUSCULES ; boutons rectangulaires (sans arrondi), fond violet, texte blanc gras ; les formes rondes sont réservées aux cercles (photos, chiffres-clés, icônes).
- Dans l'Interface Airtable (recruteur), reprendre au moins la palette (couleurs des statuts, en-têtes).

## Ce que le jury doit constater
- Nadine comprend l'architecture de son outil.
- Elle sait exécuter les 2 scénarios en direct.
- Elle sait corriger ou expliquer une panne.
→ Garder le code **simple, lisible et commenté en français** : Nadine doit pouvoir expliquer chaque partie. Éviter les frameworks et les dépendances.

## Architecture
Portail web (espace candidat) → **Make** (webhooks + scénarios planifiés) → **Airtable** → notifications par e-mail.
- Espace candidat : `espace-candidat/index.html`, un seul fichier HTML + CSS + JS sans dépendance → GitHub puis Vercel.
- Espace recruteur : Interface Airtable (pas de code ici).
- Base : Airtable `appCTd4S5kavBeZUu` (« Projet 5 – Portail recrutement (fictif) »).
- Le site ne parle **qu'à Make**. **Jamais de clé API dans le code du site.**
- Chatbot candidat : site → webhook Make → IA + FAQ sourcée, avec un « mode simplifié » par mots-clés si l'IA est en panne. Emplacement réservé : `#chatbot-root`.

## Contrat des webhooks (détail dans `docs/etape2-espace-candidat.md`)
POST JSON `{ "action": "<service>", ... }` → réponse `{ "ok": true, ... }` ou `{ "ok": false, "code": "...", "message": "..." }`.
Services : `offres` (W1), `candidature` (W2), `suivi` (W3), `reservation` (W4). Les URLs se collent dans `CONFIG.WEBHOOKS` en haut du script.
Sans URL, le site tourne en **mode démo** (données locales recopiées d'Airtable). `?demo=1` force la démo ; `?panne=1` simule une panne de Make.

## Règles à ne jamais casser
- Le filtre automatique **trie et signale, il ne refuse jamais**. Sélection, invitation et refus sont décidés par un humain.
- Aucun critère sensible : photo, âge, sexe, nationalité, origine, adresse précise, situation familiale, santé, religion.
- Le chatbot refuse poliment les demandes discriminatoires et renvoie vers l'humain. Il n'invente ni salaire, ni contrat, ni avantage absent de la fiche, et chaque réponse cite sa source.
- Suivi et réservation : dossier retrouvé avec le **N° de dossier ET l'e-mail** (même message d'erreur si l'un des deux est faux).
- RGPD : minimisation, consentement, page « Vos données », conservation 12 mois sans nouvelle candidature puis purge automatique.
- Statuts : Candidature envoyée → Dossier reçu → CV en cours d'étude → Entretien proposé → Rendez-vous confirmé → Clôturé – Retenu / Clôturé – Non retenu (libellés exacts d'Airtable, tiret long).

## Démo (fil rouge)
- **Scénario A, le candidat** : consulte une offre, pose une question au chatbot, postule (formulaire + CV), reçoit son numéro de dossier et voit sa frise « Dossier reçu ».
- **Scénario B, le recruteur** : file « À traiter », clic « CV lu » (la frise du candidat bouge), invitation en un clic, le candidat réserve un créneau, e-mails des deux côtés.
- Dossiers de démo (état de départ, détail dans `docs/etape1-base-airtable.md`) : **DLP-0007** Chloé (Dossier reçu) → clic « CV lu » · **DLP-0005** Inès (CV en cours d'étude) → clic « Inviter » · **DLP-0002** Karim (karim.haddad@example.com, Entretien proposé) → **seul dossier qui peut réserver** · **DLP-0009** Sarah (Candidature envoyée) = panne W2 · **DLP-0001** Léa (Incomplet) = délai de complément dépassé le 08/12 à 14 h 35 · un nouveau dossier Incomplet sera créé le 07/12 au soir pour la démo W6. Les dossiers créés par les tests reçoivent le numéro suivant (DLP-0021 au 03/12) : le noter, puis les supprimer avec l'accord de Nadine.

## Où en est le projet (03/12)
- ✅ Étape 0 cadrage, ✅ étape 1 base Airtable, étape 2 espace candidat livrée en première version.
- ✅ 01/12 : charte Magic Talents appliquée ; mise en ligne GitHub (`nadinebernard0309-jpg/magic-talents-espace-candidat`, public, branche `main`) + Vercel (https://magic-talents.vercel.app/, dossier racine `espace-candidat`, redéploiement à chaque push).
- ✅ 01/12 E02 : base Airtable alignée sur `docs/dictionnaire-donnees.md` (Heures par semaine, Date limite de complément, formule Étape de suivi nettoyée, descriptions de tous les champs).
- ✅ 01/12 E03 : espace candidat v2 — 7 statuts + frise à 5 étapes (panne A1 « statut inconnu »), formulaire aligné sur W2 (CV/lettre PDF 2 Mo au total en base64, disponibilités, FR/EN A1–C2, prérequis), données de démo = état Airtable du 01/12.
- ✅ 01/12 E02b : score de priorité (formules sans IA, valeurs figées) et mobilité (horaires, logement, « Mobilité déclarée » / « Mobilité à aborder »).
- ✅ 01/12 E03b : espace candidat — question de mobilité, horaires et logement affichés sur l'offre.
- ✅ 01/12 E02c : base — **lettre de motivation retirée** (Incomplet = CV manquant ; « Lettre obligatoire » et « Exig. lettre (offre) » supprimés, « Lettre de motivation » masqué) ; « Motif de refus communiqué » (choisi par le recruteur) + « Motif de refus suggéré » (formule) ; champ « Moins de 24 h » + vue « Candidatures _ Dernières 24 h » (`viwL5vMat8m5rebR8`) ; FAQ : 2 questions ajoutées, 3 réponses réécrites.
- ✅ 01/12 E03c : espace candidat — formulaire en 3 étapes (barre de progression, Retour/Continuer sans perte, un seul envoi W2), lettre retirée du formulaire et du JSON W2 (CV seul, 2 Mo) ; `?panne=w2` = panne de l'envoi seulement (saisie conservée).
- ✅ 02/12 E04 : Make — dossier « P5 – Magic Talents », scénarios **W1 Offres** et **W3 Suivi** actifs et testés (détail : `docs/scenarios-make.md`). URLs à coller en E06 : W1 `https://hook.eu1.make.com/u2bpq66n0dg8zcwfblb4ihxrn0f3tm54` · W3 `https://hook.eu1.make.com/6q8oovjk1dvkfitgc5eqqywrgdiuw1wp`. Code de panne de tous les webhooks : `INDISPONIBLE` (décision du 02/12).
- ✅ 02/12 E05 : Make – scénario « P5 – W2 Candidature » (8927751) actif et testé : contrôles (INVALIDE, FICHIER_TYPE, FICHIER_TROP_LOURD, OFFRE_FERMEE, DOUBLON), candidat créé ou mis à jour, dossier créé puis CV déposé, présélection et score figés, Journal, e-mail Gmail (connexion 12778212, jamais vers @example.com). URL W2 : `https://hook.eu1.make.com/7gx3whboouw75ywrersihn4pej7luwto`. Dossiers de test supprimés : prochain dossier réel **DLP-0016**. Commit b1afbe2.
- ✅ 02/12 E06 : espace candidat branché sur Make (W1, W2, W3 dans `CONFIG.WEBHOOKS` ; W4 vide → « La réservation en ligne n'est pas encore ouverte », réservation montrable avec `?demo=1`) ; page **« Vos données »** (`#/donnees`) ; démo sans CV = dossier Incomplet. Testé en ligne de bout en bout (DLP-0016 + e-mail réel + lien ouvert sur téléphone), puis DLP-0016 supprimé : prochain dossier réel **DLP-0017**. Commit 98708e7.
- ✅ 02/12 E07 : Make – « P5 – S6 Purge RGPD » (8928908), chaque jour à 03 h 17, **désactivé jusqu'après la soutenance** (démo = « Exécuter une fois »). Lit la vue « Candidats _ A purger », 50 maximum, Make revérifie les 12 mois ; supprime entretiens → candidatures (CV) → candidat ; Journal « Purge RGPD » anonyme. Testé (DLP-0017 + entretien sur le créneau HOT du 11/12, redevenu Libre ; Journal 32). Candidat « Test Purge RGPD » recréé sans dossier. Prochain dossier réel : **DLP-0018**.
- À faire ensuite dans l'espace candidat : complément W6 dans « Mon suivi », chatbot.
- ✅ 02/12 E08 : Interface Airtable « Magic Talents – Espace recruteur » (`pbdXI05OITDL5xI97`) créée et publiée : page **Accueil** (`pagWmf2Zi9geteI9z` : relances > 5 jours en tête, 5 compteurs, file « À traiter », liste 24 h) + **Fiche dossier** (`paggJVJy4h2PocqmA`, lecture seule sauf motif de refus, note interne, recruteur assigné ; historique du Journal). 4 boutons créés à la main par Nadine (« Mettre à jour l'entrée » + confirmation sur les 4 ; la visibilité selon le statut est payante → méthode B). Test du vrai bouton CV LU sur DLP-0007 → frise étape 2 dans Mon suivi ✓, puis remis en « Dossier reçu ». Couleurs des statuts faites par Nadine (teintes claires : les foncées et les codes hex sont payants). Ajouts du 02/12 après-midi : formule **« Action attendue »** (dit quel bouton utiliser, en tête de fiche et dans les files) et page **« Tableau de bord »** (`pagqn8SutxmXeu0AF` : à traiter, en retard, entretiens à venir, décisions, barres par statut, prochains entretiens). **E08 terminé.** Commit 0ef822d. 
- ✅ 02/12 E09 : Make – « P5 – S5 Statuts (e-mails après un clic recruteur) » (8939862), actif, **à la demande** (« Exécuter une fois » après le clic). Méthode (b) choisie (même Gmail et même Journal que W2 ; Make Core). Champs ajoutés : « Dernier statut notifié » (`fldg8YGObr8xTqxRn`, écrit seulement par Make = ancien statut + anti-doublon) et « Prénom candidat ». E-mails CV lu, invitation (« Cette invitation n'implique pas une décision d'embauche. » + lien `#/suivi?n=`), Retenu, Non retenu (seulement si motif choisi + phrase du motif + « Nos autres offres… »). Adresses `@example.com` → boîte de test boîte de test de Nadine (alias « +p5test »), objet « [Démo] ». Testé sur DLP-0007 (Journal 33-36), remis en « Dossier reçu » (statut + Dernier statut notifié). **Pour remettre un dossier de démo en état : changer Statut ET Dernier statut notifié ensemble.**
- ✅ 02/12 E10 partie 1 : Make – « P5 – W4 Réservation » (8940571), actif. URL W4 : `https://hook.eu1.make.com/2acjg5x2i7vdujtjcfaa8qbls575eadl`. Retrouve le dossier (N° + e-mail), revérifie Peut réserver (sinon NON_INVITE) et Disponibilité = Libre + même offre (sinon CRENEAU_PRIS), crée l'entretien « Confirmé », relit le créneau (anti-double réservation), écrit Statut **et** Dernier statut notifié = « Rendez-vous confirmé », répond `{ok:true, rendezVous}`, Journal « Créneau réservé » (Candidat), e-mails candidat + recruteur (example.com → boîte de test). Testé (NON_INVITE, INTROUVABLE, INVALIDE, CRENEAU_PRIS ×2, réussite DLP-0002 : Journal 45-47), puis état de départ remis (entretien supprimé, DLP-0002 en Entretien proposé). Détail : `docs/scenarios-make.md` §6 ter.
- ✅ 03/12 E10 partie 2 : URL W4 collée dans `CONFIG.WEBHOOKS`, badge « Connecté à Make · 4/4 » (commit 5f6489d, en ligne sur Vercel). Recette n° 1 en réel (`docs/recette.md`) : scénario A ≈ 6 s machine (W2 4,5 s → **DLP-0020**), scénario B ≈ 40 s machine (CV lu DLP-0007, invitation + réservation DLP-0005, e-mails candidat et recruteur, Journal 48-57). Aucune panne. Remise en état : DLP-0007 « Dossier reçu », DLP-0005 « CV en cours d'étude » (statut + Dernier statut notifié), entretien n° 5 passé en « Annulé » (créneau 09/12 09:30 Libre). DLP-0020, le candidat « Test Recette » et l'entretien de test supprimés avec l'accord de Nadine (03/12, 7 h 40). Prochain dossier réel : **DLP-0021**.
- ✅ 03/12 : Nadine a vérifié les e-mails (conformes) et rejoué CV LU, INVITER et la réservation sur DLP-0007 (invitation → rendez-vous ≈ 1 min) ; DLP-0007 remis en « Dossier reçu », entretien n° 6 passé en « Annulé ». E10 « Fait » dans le tableau de bord. Version stable : commit f742b8a.
- ✅ 03/12 E11 : page **Offres** (`paggy5brEGciJMnmk`, onglets En ligne / À valider / Fermées, Nb candidatures), **Entretiens à venir** (`pagNd6AoJurO6LPRH`), formulaire autonome **Créer une offre** (`pagdxKmsI9rlRSedG`, arrive en brouillon, **à publier par Nadine**), fiches offre responsable / chargé. Droits par rôle (dictionnaire v1.6) : champ Recruteurs « Rôle » (Claire, Julien chargés ; Sonia responsable ; **Marc Dubois** manager terrain fictif), pages « Claire – Accueil & exploitation » et « Julien – Restauration » (filtre fixe sur « Famille (texte) »), Interface séparée **« Magic Talents – Manager terrain »** (`pbdYSAWODim2HfmCN`, Marc voit DLP-0003 avec CV et message, sans score). Offres : « Exigences validées » + « Étape offre ». Test W1 : brouillon absent → Ouverte visible → Fermée disparue ; ?panne=1 et ?demo=1 OK. Offres de test (OFF-TEST-E11, OFF-RES-010, OFF-RES-05) supprimées avec l'accord de Nadine (03/12, 8 h 34) : il reste les 3 offres de démo ; prochaine offre = n° 6. Boutons PUBLIER / FERMER ajoutés par Nadine, formulaire publié. Correctifs du 03/12 : Statut offre retiré de la fiche chargé ; valeur par défaut de Statut offre = **Suspendue** (jamais Ouverte) ; **Référence automatique** (champ « N° offre » + formule « Référence calculée » + automatisation Airtable `wflqFAcVYjojyAn2v`, active) : testé, nouvelle offre → OFF-RES-05 ; Make et le site inchangés. Pas de partage réel (cas fictif) : accès par rôle expliqué à l'oral (`espace-recruteur.md` §8.6). Commit 61d1ca9 (poussé sur GitHub).
- ✅ 03/12 E12 (site et docs) : revue sécurité → **`docs/securite.md`**. Aucune clé ni token dans le dépôt ni dans les 36 commits ; adresse Gmail de Nadine retirée des docs actuels (option b, l'historique la garde). Limite d'essais « Mon suivi » côté site (5 « introuvable » d'affilée → bouton bloqué 1 min, compteur en mémoire, testé en `?demo=1`) ; `espace-candidat/vercel.json` (en-têtes noindex, anti-cadre, nosniff). Vérifiés : champ piège, rien de personnel dans l'URL sauf le N°, rien dans localStorage en mode connecté, noindex. **Make : `TROP_ESSAIS` dans W3 et W4** (Data store « P5 – Essais suivi » 282631, clés N° et empreinte e-mail par heure, 5 échecs ; testé, magasin vidé). Icône d’onglet dans la page (plus de 404). Réservation réussie rejouée sur DLP-0002 (Journal « Créneau réservé » + 2 e-mails), puis remise en état : entretien « Annulé », DLP-0002 « Entretien proposé ». **E12 Fait** dans le tableau de bord.
- Ensuite (planning du 03/12) : **E12b** complément W6 dans « Mon suivi » · **E12c** règle des 8 jours dans S6 (DLP-0001 à garder jusqu'à la démo) — puis vendredi 04/12 : E13-E14 chatbot, E15 tests utilisateurs, E16 recette + version figée, E17 kit démo. Support de soutenance : week-end et lundi 07/12.

## Documents de référence (dans `docs/`)
- `feuille-de-route-projet5.md` : attentes du formateur, choix techniques, étapes, planning, barème.
- `etape1-base-airtable.md` : tables, champs, vues (avec leurs ID), données de démo.
- `etape2-espace-candidat.md` : écrans, états, modes, contrat des webhooks.
- `espace-recruteur.md` : Interface Airtable (pages, IDs, boutons, couleurs, test E08).
Ces docs sont des copies du Projet claude.ai « DisneyLand _ Recrutement » au 30/11. Les tenir à jour ici quand une décision change.

## Façon de travailler
- Répondre en français, simplement, en expliquant ce qui change et pourquoi.
- Avant de modifier `index.html`, vérifier que le mode démo et le scénario de démo marchent toujours.
- Faire des commits Git petits et fréquents, avec un message en français, pour pouvoir revenir à une version stable avant la soutenance.
- Noter chaque panne rencontrée (symptôme → diagnostic → correction) dans `docs/pannes.md` : elles serviront à la soutenance.
