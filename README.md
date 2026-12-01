# Magic Talents – Espace candidat

> **Projet pédagogique fictif – The Bridge, sans lien avec The Walt Disney Company.**
> Cas d'étude inspiré de Disneyland Paris. Offres, données et réponses fictives. Aucun logo ni image Disney.

- **Site en ligne** : https://magic-talents-espace-candidat-espac.vercel.app/
- **Code source** : https://github.com/nadinebernard0309-jpg/magic-talents-espace-candidat

Projet 5 de la formation The Bridge (Nadine Bernard) : un portail de recrutement fictif.
Le candidat consulte les offres, postule, reçoit un numéro de dossier, suit l'avancement de sa candidature et réserve son entretien.

## Architecture

Portail web (ce dépôt) → **Make** (webhooks) → **Airtable** → e-mails.
Le site ne parle qu'à Make : **aucune clé API dans le code**.

- `espace-candidat/index.html` : l'espace candidat complet, en un seul fichier (HTML + CSS + JavaScript), sans build ni bibliothèque.
  Seules les polices (Lilita One, Nunito, Montserrat) viennent de Google Fonts ; sans réseau, le site s'affiche en Arial.
- `docs/` : documents de travail (base Airtable, écrans, feuille de route).

## Ouvrir le site en local

Double-cliquer sur `espace-candidat/index.html` suffit pour l'ouvrir dans le navigateur.
Tant que les URLs des webhooks sont vides, le site tourne en **mode démo** avec des données locales.

Dossiers de démo : `DLP-0002` + `karim.haddad@example.com` (peut réserver un entretien).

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
