# Magic Talents – Espace candidat

> **Projet pédagogique fictif – The Bridge, sans lien avec The Walt Disney Company.**
> Cas d'étude inspiré de Disneyland Paris. Offres, données et réponses fictives. Aucun logo ni image Disney.

- **Site en ligne** : https://magic-talents.vercel.app/
- **Code source** : https://github.com/nadinebernard0309-jpg/magic-talents-espace-candidat

Projet 5 de la formation The Bridge (Nadine Bernard) : un portail de recrutement fictif.
Le candidat consulte les offres, postule (CV en PDF, disponibilités, niveaux de langue), reçoit un numéro de dossier, suit l'avancement de sa candidature sur une frise à 5 étapes et réserve son entretien.
Des règles visibles signalent ce qui manque ; une personne de l'équipe recrutement lit chaque dossier et décide.

## Architecture

Portail web (ce dépôt) → **Make** (webhooks W1 à W6, plus S5, S6 et R0) → **Airtable** → e-mails.
Schéma d'une page : [`docs/kit-demo/architecture.md`](docs/kit-demo/architecture.md) (version imprimable : `architecture.html` / `architecture.pdf`).
Le site ne parle qu'à Make : **aucune clé API dans le code**.

- `espace-candidat/index.html` : l'espace candidat complet, en un seul fichier (HTML + CSS + JavaScript), sans build ni bibliothèque.
  Seules les polices (Lilita One, Nunito, Montserrat) viennent de Google Fonts ; sans réseau, le site s'affiche en Arial.
- `docs/` : documents de travail. `dictionnaire-donnees.md` fait foi pour les noms de champs et les valeurs ; `etape2-espace-candidat.md` décrit les écrans ; `pannes.md` liste les pannes rencontrées.

## Ouvrir le site en local

Le plus fiable : passer par un petit serveur web local (les liens `#/…` et le stockage de démo ne marchent pas toujours en ouvrant le fichier directement, voir `docs/pannes.md`).
Avec `?demo=1` (ou si une URL de webhook est vide), le site tourne en **mode démo** avec des données locales, sans appeler Make.

Dossiers de démo (état de départ d'Airtable ; remis en place par le scénario Make **R0**, voir « Relancer la démo ») :

| Dossier | E-mail | Ce qu'on voit dans « Mon suivi » |
|---|---|---|
| DLP-0002 | karim.haddad@example.com | Entretien proposé → **seul dossier qui peut réserver** |
| DLP-0005 | ines.diallo@example.com | CV en cours d'étude |
| DLP-0007 | chloe.garcia@example.com | Dossier reçu |
| DLP-0001 | lea.moreau@example.com | Dossier reçu + « Il manque : CV » avec la date limite (08/12/2026 à 14:35) et le bouton ENVOYER MON CV (complément W6) |
| DLP-0009 | sarah.lambert@example.com | Enregistrement en cours (panne W2) |
| DLP-0006 / DLP-0010 | lucas.petit@ / hugo.fontaine@example.com | Décision (non retenu / retenu) |

Le CV doit être un vrai PDF, 2 Mo au maximum (plus de lettre de motivation depuis le 01/12).
Un dossier sans CV est « Incomplet » : le candidat a **8 jours** pour ajouter son CV dans « Mon suivi » (complément W6), sinon la candidature est supprimée.

## Paramètres utiles pour la démonstration

| Adresse | Effet |
|---|---|
| `?demo=1` | force le mode démo, même si les webhooks sont renseignés |
| `?panne=1` | simule une panne de Make (pour montrer les messages d'erreur) |
| `?panne=w2` | seul l'envoi de la candidature tombe en panne : la saisie est conservée |
| `?panne=w6` | seul l'envoi du CV manquant (« Mon suivi ») tombe en panne : le fichier reste sélectionné |

Ces paramètres se combinent : `?demo=1&panne=w6`.

## Brancher Make

En haut du script de `espace-candidat/index.html`, les URLs des webhooks sont dans `CONFIG.WEBHOOKS` (branchées depuis le 02/12) :

```js
WEBHOOKS: {
  offres:      "https://hook.eu1.make.com/…",  // W1 – lire les offres ouvertes
  candidature: "https://hook.eu1.make.com/…",  // W2 – nouvelle candidature
  suivi:       "https://hook.eu1.make.com/…",  // W3 – suivi (n° de dossier + e-mail)
  reservation: "https://hook.eu1.make.com/…",  // W4 – réservation d'un créneau
  complement:  "https://hook.eu1.make.com/…",  // W6 – ajout du CV d'un dossier incomplet
  chatbot:     "https://hook.eu1.make.com/…"   // W5 – chatbot (IA + FAQ, mode simplifié si panne)
}
```

Une URL vide = ce service reste en mode démo. Le badge du pied de page indique « Connecté à Make · 6/6 » (W1 à W6, chatbot compris).
Ces adresses ne sont pas des clés secrètes : Make revérifie tout ce qu'il reçoit, et seul Make parle à Airtable.

## Mise en ligne

Le site est hébergé sur Vercel, relié à ce dépôt GitHub (dossier racine : `espace-candidat`).
Chaque `git push` sur la branche `main` redéploie automatiquement le site.

```
git add .
git commit -m "Message en français"
git push
```

## État final (04/12/2026)

- Version figée : étiquette Git **`v1.0-soutenance`** (site = commit `f01e624`, servi par Vercel). Retour arrière : `docs/recette.md`, fin.
- Recette n° 2 : 0 KO (`docs/recette.md`). Tâches E01 à E17 : toutes faites.
- Make (dossier « P5 – Magic Talents ») : W1 Offres, W2 Candidature, W3 Suivi, W4 Réservation, W5 Chatbot, W6 Complément **actifs** ; S5 Statuts actif « à la demande » ; **S6 Purge RGPD désactivé jusqu'après la soutenance** ; R0 Remise à zéro « à la demande ». Détail : `docs/scenarios-make.md`.
- Airtable : base `appCTd4S5kavBeZUu` ; espace recruteur = Interface « Magic Talents – Espace recruteur ».

## Relancer la démo

1. Make → **« P5 – R0 Remise à zéro de la démo »** → **Exécuter une fois** (≈ 4 s, aucun e-mail). Le Journal reçoit une ligne « Remise à zéro (démo) » qui dit ce qui a été remis.
2. R0 ne supprime jamais un dossier dont la case **« Dossier de démo (protégé) »** est cochée, ni un dossier dont l'adresse n'est pas en `@example.com`.
3. Vérifier la liste « avant de monter sur scène » : [`docs/kit-demo/avant-scene.md`](docs/kit-demo/avant-scene.md).

## Kit démo et passation (`docs/kit-demo/`)

| Fichier | À quoi il sert |
|---|---|
| `architecture.md` / `.html` / `.pdf` | Le schéma d'une page : site → webhooks → scénarios → tables → e-mails, avec les noms exacts |
| `ou-chercher.md` | Par symptôme (la frise ne bouge pas, pas d'e-mail, chatbot muet, aucun créneau…) : où regarder, dans l'ordre |
| `avant-scene.md` | La liste à cocher : comptes connectés, onglets, état des scénarios, R0, vidéo de secours |
