# Magic Talents – Espace candidat

> **Projet pédagogique fictif – The Bridge, sans lien avec The Walt Disney Company.**
> Cas d'étude inspiré de Disneyland Paris. Offres, données et réponses fictives. Aucun logo ni image Disney.

- **Site en ligne** : https://magic-talents.vercel.app/
- **Code source** : https://github.com/nadinebernard0309-jpg/magic-talents-espace-candidat

Projet 5 de la formation The Bridge (Nadine Bernard) : un portail de recrutement fictif.
Le candidat consulte les offres, postule (CV en PDF, disponibilités, niveaux de langue), reçoit un numéro de dossier, suit l'avancement de sa candidature sur une frise à 5 étapes et réserve son entretien.
Des règles visibles signalent ce qui manque ; une personne de l'équipe recrutement lit chaque dossier et décide.

## Architecture

Portail web (ce dépôt) → **Make** (webhooks) → **Airtable** → e-mails.
Le site ne parle qu'à Make : **aucune clé API dans le code**.

- `espace-candidat/index.html` : l'espace candidat complet, en un seul fichier (HTML + CSS + JavaScript), sans build ni bibliothèque.
  Seules les polices (Lilita One, Nunito, Montserrat) viennent de Google Fonts ; sans réseau, le site s'affiche en Arial.
- `docs/` : documents de travail. `dictionnaire-donnees.md` fait foi pour les noms de champs et les valeurs ; `etape2-espace-candidat.md` décrit les écrans ; `pannes.md` liste les pannes rencontrées.

## Ouvrir le site en local

Le plus fiable : passer par un petit serveur web local (les liens `#/…` et le stockage de démo ne marchent pas toujours en ouvrant le fichier directement, voir `docs/pannes.md`).
Tant que les URLs des webhooks sont vides, le site tourne en **mode démo** avec des données locales.

Dossiers de démo (état de départ d'Airtable, 01/12) :

| Dossier | E-mail | Ce qu'on voit dans « Mon suivi » |
|---|---|---|
| DLP-0002 | karim.haddad@example.com | Entretien proposé → **seul dossier qui peut réserver** |
| DLP-0005 | ines.diallo@example.com | CV en cours d'étude |
| DLP-0007 | chloe.garcia@example.com | Dossier reçu |
| DLP-0001 | lea.moreau@example.com | Dossier reçu + « Il manque : CV » |
| DLP-0009 | sarah.lambert@example.com | Enregistrement en cours (panne W2) |
| DLP-0006 / DLP-0010 | lucas.petit@ / hugo.fontaine@example.com | Décision (non retenu / retenu) |

Le CV doit être un vrai PDF, 2 Mo au maximum avec la lettre.

## Paramètres utiles pour la démonstration

| Adresse | Effet |
|---|---|
| `…/index.html?demo=1` | force le mode démo, même si les webhooks sont renseignés |
| `…/index.html?panne=1` | simule une panne de Make (pour montrer les messages d'erreur) |

## Brancher Make

En haut du script de `espace-candidat/index.html`, coller les 4 URLs de webhooks dans `CONFIG.WEBHOOKS` :

```js
WEBHOOKS: {
  offres:      "",  // W1 – lire les offres ouvertes
  candidature: "",  // W2 – nouvelle candidature
  suivi:       "",  // W3 – suivi (n° de dossier + e-mail)
  reservation: ""   // W4 – réservation d'un créneau
}
```

Une URL vide = ce service reste en mode démo.

## Mise en ligne

Le site est hébergé sur Vercel, relié à ce dépôt GitHub (dossier racine : `espace-candidat`).
Chaque `git push` sur la branche `main` redéploie automatiquement le site.

```
git add .
git commit -m "Message en français"
git push
```
