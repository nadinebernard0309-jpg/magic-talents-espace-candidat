# Avant de monter sur scène – Magic Talents (soutenance du mardi 08/12/2026, après-midi)

Liste à cocher dans l'ordre. *Pourquoi une liste : le jour J, le stress fait oublier l'évident ; chaque ligne vient d'une panne vraiment vécue cette semaine (`pannes.md`).*

## Ce week-end (05-06/12)

- [ ] **Enregistrer la vidéo de secours** (5 à 6 min, sans son ou commentée) : scénario A (offre → question au chatbot → candidature → N° de dossier → frise « Dossier reçu ») puis scénario B (CV LU → frise étape 2 → INVITER → réservation → e-mails des deux côtés → Journal). Lancer **R0** avant l'enregistrement. *Pourquoi : si le réseau de la salle tombe, je montre la vraie chaîne enregistrée au lieu de raconter.*
- [ ] Faire les **captures d'écran** pour le support (le journal des webhooks Make n'est gardé que 3 jours : les faire après le 05/12).
- [ ] Imprimer le **schéma d'architecture** (`docs/kit-demo/architecture.pdf`, une page A4 paysage) et cette liste.
- [ ] 06/12 à 10 h 35 : le compteur Make repart à 10 000 opérations (une répétition complète < 100).

## Lundi 07/12 au soir (répétition générale)

1. [ ] Répétition complète des scénarios A et B, et des 2 pannes (`pannes.md`, fin).
2. [ ] **Lancer R0** (Make → « P5 – R0 Remise à zéro de la démo » → **Exécuter une fois**), vérifier la ligne « Remise à zéro (démo) » au Journal.
3. [ ] **Ensuite seulement**, créer le dossier « Incomplet » de la démo W6 par le portail (offre au choix, **sans CV**, adresse `…@example.com`), noter son N° (DLP-0029 ou suivant), puis **cocher « Dossier de démo (protégé) »** sur ce dossier dans Airtable. *Pourquoi cet ordre : R0 retire les lignes du Journal écrites depuis la remise à zéro précédente, et supprime tout dossier `@example.com` non coché.*
4. [ ] Tester le complément W6 sur ce dossier **seulement si on veut la démo « réussite »** ; sinon le garder Incomplet pour le montrer en direct. (Après un complément réussi, il n'est plus « Incomplet » : R0 ne le remet pas en Incomplet.)
5. [ ] Ne plus lancer de test après ça, sauf R0.

## Mardi 08/12 – une heure avant

### Comptes connectés (sur le PC de la démo)

- [ ] **Make** (eu1.make.com), compte de Nadine.
- [ ] **Airtable**, compte de Nadine (base « Projet 5 – Portail recrutement (fictif) »).
- [ ] **Gmail** : la boîte de test (alias « +p5test »), pour montrer les e-mails « [Démo] ».
- [ ] **Vercel** et **GitHub** (en cas de retour à la version figée `v1.0-soutenance`, `recette.md`).
- [ ] Wi-Fi de la salle testé + **partage de connexion du téléphone** prêt.

### Make : l'état de chaque scénario, un par un

| Scénario | État attendu |
|---|---|
| P5 – W1 Offres, W2 Candidature, W3 Suivi, W4 Réservation, W5 Chatbot, W6 Complément | **ON** |
| P5 – S5 Statuts (e-mails après un clic recruteur) | **ON** (planification « à la demande ») |
| P5 – S6 Purge RGPD | **OFF** (démo par « Exécuter une fois ») |
| P5 – R0 Remise à zéro de la démo | ON (à la demande) |

- [ ] Files d'attente des webhooks **vides** (une demande en attente s'exécute dès qu'on rallume).
- [ ] **Lancer R0** une dernière fois → Journal : « Remise à zéro (démo) » avec « Statuts remis : aucun » ou la liste des dossiers remis.

### Contrôle rapide de l'état de départ (2 min)

- [ ] DLP-0007 Chloé : Dossier reçu · DLP-0005 Inès : CV en cours d'étude · DLP-0002 Karim : Entretien proposé (Peut réserver = Oui).
- [ ] Entretiens : seulement n° 1 (DLP-0003) et n° 2 (DLP-0008), « Confirmé ».
- [ ] Candidat « Test Purge RGPD » présent (À purger = Oui) pour la démo de S6.
- [ ] Site : badge « Connecté à Make · 6/6 ».

### Onglets à ouvrir, dans l'ordre de la démo

1. Le site : https://magic-talents.vercel.app/
2. Le site en secours : https://magic-talents.vercel.app/?panne=1 (et `?demo=1` si Make ne répond plus du tout)
3. Interface Airtable « Magic Talents – Espace recruteur » : page Accueil (file « À traiter »)
4. Interface Airtable : Fiche dossier (historique du Journal)
5. Airtable, la base : table Journal, vue « Journal _ Derniers événements »
6. Make : dossier « P5 – Magic Talents » (pour « Exécuter une fois » S5, et les pannes)
7. Gmail : boîte de test
8. Le schéma d'architecture (`docs/kit-demo/architecture.html`)
9. La vidéo de secours (fichier local, pas en ligne)

### Pendant la démo

- Après chaque clic recruteur : Make → S5 → **Exécuter une fois** (sinon pas d'e-mail).
- Panne n° 2 (statut inconnu) : **ne pas lancer S5** entre les deux modifications.
- Une panne imprévue : `docs/kit-demo/ou-chercher.md` (site → historique Make → Airtable → Journal).

## Si R0 ne marche pas (remise à la main, 3 min)

1. Candidatures : DLP-0007 → Statut **et** Dernier statut notifié = « Dossier reçu » ; DLP-0005 → « CV en cours d'étude » ; DLP-0002 → « Entretien proposé ». Toujours les **deux** champs ensemble (sinon S5 renvoie un e-mail).
2. Entretiens : passer en « Annulé » tout entretien autre que n° 1 et n° 2 (le créneau redevient Libre).
3. Dossiers de test : les laisser (ils ne gênent pas la démo) ; les supprimer après.

## Après la soutenance

- Activer S6 (planification) et le mode « confidentiel » de W2, W4, W5, W6, S5, S6 (`scenarios-make.md` §10).
- Désactiver R0 (inutile hors démo), supprimer l'option « Clôturé - Non retenu » (tiret court) si la panne n° 2 a été montrée.
- Supprimer les données de test (case « Données de test ») et le champ « Lettre de motivation ».
