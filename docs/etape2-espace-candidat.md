# Étape 2 — Espace candidat (30/11)

Fichier unique : `espace-candidat/index.html`. HTML + CSS + JS, sans dépendance → à pousser sur GitHub puis Vercel (comme Hopper).
Portail **Magic Talents**, bandeau « Projet pédagogique fictif – The Bridge, sans lien avec The Walt Disney Company » permanent (dans l'en-tête collant), aucun logo ni image Disney. Charte graphique : voir CLAUDE.md (variables CSS en haut du `<style>` de `index.html`).

## Écrans
| Adresse | Écran | Contenu |
|---|---|---|
| `#/` | Offres | Accroche, 3 offres ouvertes, filtre par famille, squelettes de chargement |
| `#/offre/OFF-ACC-01` | Détail | Missions, profil, étapes du recrutement, encadré (contrat, lieu, 35 h, horaires, réf.) |
| `#/postuler/OFF-ACC-01` | Candidature | Prénom, nom, e-mail, téléphone, ville, disponibilité, expérience, niveau d'anglais, motivation (30 à 1 500 caractères), consentement RGPD. Pas de CV, de photo ni de date de naissance (minimisation) |
| (après envoi) | Confirmation | N° de dossier en grand + bouton copier, prochaines étapes, lien « Suivre mon dossier » |
| `#/suivi` | Mon suivi | N° de dossier + e-mail → frise des 5 statuts → choix de créneau **seulement si « Entretien proposé »** |

## États gérés
- Chargement : squelettes, boutons « Envoi en cours… » désactivés (pas de double envoi).
- Erreurs de saisie : message sous chaque champ, résumé en haut, focus sur le 1er champ à corriger. L'erreur disparaît dès que la saisie est corrigée.
- Erreurs du service : délai dépassé (12 s), réseau, HTTP, refus. La saisie est conservée et un bouton « Réessayer » s'affiche.
- Cas métier : doublon (même e-mail + même offre), dossier introuvable (même message si le numéro OU l'e-mail est faux, pour ne rien révéler), réservation sans invitation, créneau pris entre-temps (la liste se recharge).
- Anti-robot : champ piège invisible.
- Mobile : testé en 390 px, sans défilement horizontal.

## Modes (badge en pied de page)
- **Mode démo** : une URL de webhook vide → données locales recopiées d'Airtable (offres, 10 créneaux, DLP-0001 à DLP-0010). Les nouvelles candidatures (DLP-0011…) et les réservations sont gardées dans le navigateur. Le bouton « Réinitialiser la démo » remet tout à zéro.
- **Connecté à Make** : il suffit de coller les URLs dans `CONFIG.WEBHOOKS` en haut du script. Le passage peut se faire service par service (le badge affiche « Make : 2/4 services connectés »).
- `?demo=1` force la démo (vidéo de secours) ; `?panne=1` simule une panne de Make (pour la question « et en cas de panne ? »).

## Contrat des webhooks Make (pour l'étape 4)
Le site envoie un POST JSON avec `{ "action": "<service>", ... }`. Make répond via le module **Webhook response** : statut 200, en-têtes `Content-Type: application/json` et `Access-Control-Allow-Origin: *`.
Toute réponse a la forme `{ "ok": true, ... }` ou `{ "ok": false, "code": "...", "message": "..." }`.

| Service | Reçoit | Renvoie si ok | Codes d'échec |
|---|---|---|---|
| W1 `offres` | — | `offres: [{ id, ref, intitule, famille, contrat, lieu, heures, datePublication, resume, missions, profil, etapes }]` (missions / profil / etapes : texte à lignes « - » ou tableau, les deux marchent) | — |
| W2 `candidature` | `offreId, offreRef, offreIntitule, prenom, nom, email, telephone, ville, disponibilite (AAAA-MM-JJ), experience, anglais, motivation, consentement, source` | `numeroDossier: "DLP-0011"` | `DOUBLON` |
| W3 `suivi` | `numeroDossier, email` (déjà normalisés : DLP-0002, minuscules) | `dossier: { numero, prenom, intitule, statut, rendezVous (libellé ou null), creneaux: [{ id, libelle, duree }] }`. creneaux n'est rempli que si Peut réserver = Oui (créneaux Libres de l'offre) | `INTROUVABLE` |
| W4 `reservation` | `numeroDossier, email, creneauId` | `rendezVous: "09/12/2026 à 10:00 – Visio"` | `INTROUVABLE`, `NON_INVITE`, `CRENEAU_PRIS` |

Règle de sécurité : W3 et W4 cherchent toujours le dossier avec le numéro **ET** l'e-mail ; W4 vérifie de nouveau « Peut réserver » et « Disponibilité = Libre » côté Make, sans faire confiance au site.

## Scénario de démo prêt
1. Offres → Serveur → Postuler → DLP-0011 affiché.
2. Mon suivi DLP-0011 → « Dossier reçu ».
3. Mon suivi DLP-0002 / karim.haddad@example.com → 3 créneaux → réserver → « Rendez-vous confirmé ».
4. Erreurs : mauvais e-mail (dossier introuvable), formulaire vide, `?panne=1`.

## Reste à faire
- Chatbot : emplacement `#chatbot-root` réservé (étape 5).
- Mise en ligne GitHub + Vercel, puis branchement des webhooks (étape 4).
