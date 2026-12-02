# Scénarios Make – Magic Talents (Projet 5)

Version 1 – 02/12/2026 (tâche E04 : W1 Offres et W3 Suivi). Référence du contrat : `dictionnaire-donnees.md` §4.
Le site ne parle **qu'à Make** ; Make est le seul à lire et écrire dans Airtable (`appCTd4S5kavBeZUu`). Aucune clé dans le site.

## 1. Où sont les choses dans Make

| Élément | Valeur | Pourquoi |
|---|---|---|
| Compte | Organisation « My Organization », équipe « My Team », zone **eu1** | Données hébergées en Europe (RGPD). |
| Dossier | **P5 – Magic Talents** (id 424219) | Le jury voit d'un coup d'œil les scénarios du projet, séparés des anciens exercices. |
| Connexion Airtable | « Nadine's Airtable OAuth connection » **12744416** (expire le 04/01/2027) | Elle voit la base du projet et n'était utilisée par aucun autre scénario ; elle reste valable après la soutenance. |
| Structures de données | « P5 – W1 offre (une offre) » (736359) · « P5 – W3 réponse suivi » (736370) | Make fabrique le JSON lui-même : les guillemets et retours à la ligne des textes Airtable sont échappés sans risque. |
| Webhooks | « P5 – W1 Offres » (4214157) · « P5 – W3 Suivi » (4214158) | Un webhook par service, comme dans le contrat : une panne sur l'un ne bloque pas l'autre. |

**URLs à coller dans `CONFIG.WEBHOOKS` (E06)** :
```js
offres:      "https://hook.eu1.make.com/u2bpq66n0dg8zcwfblb4ihxrn0f3tm54",  // W1
suivi:       "https://hook.eu1.make.com/6q8oovjk1dvkfitgc5eqqywrgdiuw1wp",  // W3
```

## 2. Plan Make et conséquences pour la démo

| Point | Valeur relevée le 02/12 | Ce que ça implique |
|---|---|---|
| Offre | **Core** (payante, mensuelle) | Pas les limites du plan gratuit. |
| Opérations | 10 000 / mois ; **9 780 restantes** ; remise à zéro le **06/12 à 10 h 35** | Le compteur repart à 10 000 deux jours avant la soutenance. |
| Coût d'un appel | W1 ≈ 5 opérations ; W3 ≈ 13 (dossier trouvé) ou 4 (introuvable) | Une répétition complète de démo coûte moins de 100 opérations : aucun risque de panne de crédits. |
| Intervalle minimal de planification | **1 minute** (et non 15 min comme en gratuit) | S5 et S6 (scénarios planifiés) peuvent tourner chaque minute pendant la démo ; « Exécuter une fois » reste le plus sûr devant le jury (dictionnaire §7 à mettre à jour). |
| Webhooks | Déclenchement **immédiat** ; file d'attente 667 appels | Un scénario webhook actif ne consomme rien tant que personne ne l'appelle : on peut le laisser actif. |
| Priorité d'exécution | « low » | Petit délai possible aux heures chargées ; mesuré 0,7 à 2,8 s par appel. Le site attend 12 s : marge large. |
| Journal des webhooks | conservé 3 jours ; historique des exécutions 30 jours | Faire les captures d'écran pour la soutenance après le 05/12. |

## 3. W1 « P5 – W1 Offres » (scénario 8917069)

- **Déclencheur** : webhook « P5 – W1 Offres », immédiat. Le site envoie `{"action":"offres"}`.
- **Modules** (noms affichés dans Make) :
  1. *Réception de la demande du site (W1)* – webhook.
  2. *Lire les offres ouvertes (vue Offres ouvertes)* – Airtable « Search records », table Offres, vue `viwxoLMdSEbWxhwGm`, tri par date de publication (la plus récente d'abord), 50 maximum. *Pourquoi la vue : c'est Airtable qui décide ce qui est « ouvert » ; Make ne recopie pas la règle.*
  3. *Mettre les offres au format du contrat* – « Aggregate to JSON » avec la structure « P5 – W1 offre ». Renomme les champs Airtable en noms du contrat (`intitule`, `famille`…). `prerequis` est toujours `true`/`false` ; `salaire` vaut `null` si la fourchette est vide.
  4. *Répondre au site (liste des offres)* – « Webhook response », statut 200, en-têtes `Content-Type: application/json` et `Access-Control-Allow-Origin: *`.
- **Réponse** : `{ "ok": true, "offres": [ { id, ref, intitule, famille, contrat, lieu, heures, datePublication, resume, missions, profil, etapes, salaire, horaires, logement, exigences: { disponibilites, francais, anglais, prerequis, libellePrerequis } } ] }`. Pas de « Lettre obligatoire » (retirée en v1.4). Champs internes jamais envoyés : Statut offre, Annonce réelle, Nb candidatures.
- **Route d'erreur** (sur le module 2) : *Erreur : répondre INDISPONIBLE au site* → *Erreur : écrire la ligne Erreur dans le Journal* (Événement « Erreur », Acteur « Make (automatique) », Détail = message d'Airtable) → *Erreur traitée : arrêter proprement*.
  *Pourquoi répondre avant d'écrire : si Airtable est en panne, l'écriture du Journal échouera aussi ; le candidat reçoit quand même une réponse claire.*

## 4. W3 « P5 – W3 Suivi » (scénario 8917216)

- **Déclencheur** : webhook « P5 – W3 Suivi », immédiat. Le site envoie `{"action":"suivi","numeroDossier":"DLP-0002","email":"karim.haddad@example.com"}`.
- **Modules** :
  1. *Réception de la demande du site (W3)*.
  2. *Chercher le dossier (N° dossier ET e-mail)* – formule Airtable :
     `AND({N° dossier}='DLP-0002', LOWER(ARRAYJOIN({E-mail candidat}))='karim.haddad@example.com')`.
     Make met le N° en majuscules et l'e-mail en minuscules, enlève les espaces et les apostrophes. *Les majuscules ne comptent pas ; l'apostrophe est retirée car c'est le seul caractère qui permettrait de modifier la formule (injection).*
  3. *Regrouper le résultat (0 ou 1 dossier)* – agrégateur : donne toujours une réponse, même quand rien n'est trouvé.
  4. *Dossier trouvé ou non ?* – routeur :
     - route **Introuvable** (l'identifiant du dossier n'existe pas) → *Répondre INTROUVABLE (même réponse si N° ou e-mail faux)*. *Une seule réponse pour les deux cas : on ne révèle pas qu'un numéro existe.*
     - route **Dossier trouvé** :
       6. *Lire le prénom du candidat* (table Candidats) ;
       7. *Lire l'offre du dossier (liste de ses créneaux)* ;
       8. *Chercher l'entretien confirmé du dossier* + 9. *Regrouper l'entretien (0 ou 1)* ;
       10. *Lire le créneau du rendez-vous* + 11. *Regrouper le rendez-vous (0 ou 1)* ;
       12. *Chercher les créneaux libres de l'offre (si Peut réserver = Oui)* – formule `AND(<Peut réserver = Oui>, {Disponibilité}='Libre', <créneau de cette offre>)`, triés par date. *Si Peut réserver = Non, la formule vaut FAUX : aucun créneau n'est lu.* + 13. *Regrouper les créneaux libres (id, libellé, durée)* ;
       14. *Fabriquer la réponse au format du contrat* (« Create JSON », structure « P5 – W3 réponse suivi ») ;
       15. *Répondre au site (dossier trouvé)*.
- **Réponse si trouvé** : `{ "ok": true, "dossier": { numero, prenom, intitule, statut, etape, rendezVous, creneaux: [{ id, libelle, duree }], piecesManquantes } }`.
  `piecesManquantes` = `["CV"]` si Présélection = Incomplet, sinon `[]`. Jamais envoyés : téléphone, ville, motivation, présélection, motif, score, mobilité, note interne, recruteur.
- **Réponse si introuvable** : `{ "ok": false, "code": "INTROUVABLE", "message": "…" }`.
- **Routes d'erreur** : une sur **chaque module qui lit Airtable** (2, 6, 7, 8, 10, 12), identique à W1 ; le Détail du Journal dit quelle étape a échoué (« W3 Suivi – recherche des créneaux : … »).

## 5. Erreurs : ce que reçoit le site

| Cas | Réponse de Make | Ce que voit le candidat |
|---|---|---|
| Airtable ne répond pas, vue ou champ renommé | `{ok:false, code:"INDISPONIBLE"}` + ligne « Erreur » au Journal | « Service momentanément indisponible… » (message par défaut de `messageErreur`) |
| Scénario désactivé ou invalide | HTTP 500 ou « Accepted » sans JSON | Même message (le site traduit tout statut ≠ 200 ou JSON illisible) |
| N° ou e-mail faux | `{ok:false, code:"INTROUVABLE"}` | « Dossier introuvable – vérifiez les deux informations » |
| `?panne=1` dans l'adresse du site | Make n'est pas appelé | Message de panne simulée (inchangé) |
| `?demo=1` | Make n'est pas appelé | Données de démo du site (inchangé) |

**Décision du 02/12 (Nadine)** : le code de panne est **`INDISPONIBLE`** pour W1 à W6, comme dans le dictionnaire (§4) et le site (`?panne=1`). W1 et W3 ont été modifiés le 02/12 à 7 h 40 (ils renvoyaient `ERREUR_SERVICE` le 1er décembre). *Un seul mot partout : plus simple à expliquer.*

## 6. Tests réalisés (vrais appels depuis https://magic-talents.vercel.app)

| Test | Résultat |
|---|---|
| W1 | 3 offres (OFF-HOT-01, OFF-RES-01, OFF-ACC-01), exigences, horaires, logement « Non », salaire `null`, 0,7 à 2,8 s |
| W3 DLP-0002 + karim.haddad@example.com | `ok:true`, Karim, « Entretien proposé », étape 3, **3 créneaux libres** de son offre |
| W3 DLP-0002 + mauvais e-mail | `INTROUVABLE` |
| W3 DLP-0005 + e-mail de Karim (N° faux pour cet e-mail) | `INTROUVABLE` (même réponse) |
| W3 e-mail en majuscules (KARIM.Haddad@Example.com) | trouvé |
| W3 injection `x' OR '1'='1` | `INTROUVABLE` |
| W3 DLP-0005 Inès (CV en cours d'étude) | étape 2, **aucun créneau** (Peut réserver = Non) |
| W3 DLP-0003 Emma (Rendez-vous confirmé) | `rendezVous` « 09/12/2026 à 16:00 – Visio », aucun créneau |
| W3 DLP-0001 Léa (Incomplet) | `piecesManquantes: ["CV"]` |
| Panne volontaire W1 (vue inexistante), 01/12 | code de panne (alors `ERREUR_SERVICE`, aujourd'hui `INDISPONIBLE`) + ligne Journal « [422] View … not found » |

## 7. Anciens éléments du compte

**Fait le 02/12 avec l'accord de Nadine** : les 4 webhooks sans scénario ont été supprimés ; les 12 anciens scénarios ont été rangés dans le dossier « Archives formation » (id 424401), sans être modifiés ni activés ; les deux « Integration Webhooks » s'appellent désormais « Decathlon – Hopper (webhook + Airtable + Gmail) » et « Exercice – Webhook + agent IA ». Les connexions Airtable en double ne sont pas touchées (après la soutenance).

État relevé avant le nettoyage :

Webhooks sans scénario : « My gateway-webhook webhook » ×2 (4045853, 4054373), « My New Response webhook » ×2 (Tally 4052150, 4052377).
Anciens scénarios, tous inactifs : BackCare AI, BlackCARE, BlackCare nouvelle demande, Hub Services Decathlon (Lucie), Integration Airtable, Integration Airtable Slack, Integration Google Forms/Sheets, Integration HTTP, Integration Make AI Agent, Integration Tally, Integration Webhooks ×2.
Proposition (à valider par Nadine) : supprimer les 4 webhooks orphelins ; ranger les anciens scénarios dans un dossier « Archives formation » (ou les supprimer) ; renommer les 2 « Integration Webhooks » pour les distinguer : « Decathlon – Hopper (webhook + Airtable + Gmail) » (8415034) et « Exercice – Webhook + agent IA » (8418977). Connexions Airtable : 13 connexions en double ; à faire après la soutenance.

## 8. Points ouverts

- Connexion Airtable : elle voit **toutes** les bases de Nadine. Le dictionnaire (§3) prévoit « un jeton limité à la base » : créer une connexion autorisée sur la seule base Projet 5 (à faire par Nadine dans Make, 2 min) puis la remplacer dans les deux scénarios.
- `TROP_ESSAIS` (5 essais par heure) pas encore en place dans W3 : demande un Data store Make ; prévu en E12 (revue sécurité), validé par Nadine le 02/12.
- Si aucune offre n'est ouverte, W1 doit répondre `offres: []` ; non testé (il faudrait fermer les 3 offres).
