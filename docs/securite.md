# Sécurité – Magic Talents (Projet 5)

Version 1 – 03/12/2026 (E12, revue sécurité). À tenir à jour à chaque changement de Make, du site ou des droits.
Liens : droits par rôle → `dictionnaire-donnees.md` §3 · scénarios → `scenarios-make.md` · pannes → `pannes.md`.

**En une phrase pour le jury** : le site public ne contient aucun secret et ne sait rien faire seul ; toutes les vérifications sont refaites dans Make, qui est le seul à détenir la clé d'Airtable, et chaque recruteur ne voit dans Airtable que ce que son poste demande.

---

## 1. Recherche de secrets dans le dépôt (fait le 03/12)

| Ce qui a été cherché | Où | Résultat |
|---|---|---|
| Clés et jetons : Airtable (`pat…`, `key…`), OpenAI/Anthropic (`sk-…`), Google (`AIza…`), GitHub (`ghp_…`), Slack, Vercel, « Bearer », clés privées, `api_key=`, `password=`, `token=` | Les 12 fichiers suivis **et les 36 commits** de l'historique (`git log --all -p`) | **Aucun** |
| Fichiers dangereux ayant existé un jour (`.env`, `credentials.json`…) | Liste de tous les fichiers de l'historique | Aucun : seulement `index.html`, les `docs/*.md`, `README.md`, `CLAUDE.md`, `.gitignore` |
| Données personnelles | Historique complet | Candidats et recruteurs = **fictifs** (`@example.com`, `@recrutement-demo.example.com`). Seule donnée réelle : **l'adresse Gmail de Nadine** (et ses alias `+p5test`, `+e09`, `+e10`) dans `CLAUDE.md`, `recette.md`, `scenarios-make.md` → retirée des versions actuelles le 03/12, voir §7 |
| Identifiants techniques (base `app…`, lignes `rec…`, n° de scénarios et de connexions Make) | Docs et code | Présents, **sans risque** : ce sont des numéros d'adresse, inutilisables sans être connecté au compte Airtable ou Make de Nadine |

**Pourquoi c'est sûr** : le site n'a besoin d'aucune clé, puisqu'il ne parle qu'à Make ; la clé Airtable a été créée **dans** Make (connexion « P5 – Airtable », limitée à la seule base Projet 5) et n'a jamais été copiée ailleurs.

## 2. Les URLs de webhooks ne sont pas des clés (3 phrases pour le jury)

1. Une URL de webhook est une **adresse de boîte aux lettres** : elle permet seulement de **déposer une demande** à Make, et tout visiteur la voit de toute façon dans son navigateur (F12 › Réseau), comme sur n'importe quel site qui envoie un formulaire.
2. Elle **n'ouvre aucun accès** à Airtable ni au compte Make : chaque URL déclenche un seul scénario qui ne sait faire qu'une chose (lister les offres ouvertes, déposer une candidature, lire **un** dossier, réserver **un** créneau), et la clé Airtable reste enfermée dans Make.
3. **Make ne croit pas le site** et revérifie tout : format des champs, apostrophes retirées avant chaque recherche, N° de dossier **et** e-mail ensemble, type PDF et 2 Mo, offre ouverte, doublon, invitation réelle, créneau encore libre et de la bonne offre, et un **compteur d'échecs** (§4) ; au pire, un curieux envoie des demandes que Make refuse.

**Si une URL était abusée** (spam) : dans Make, « Webhooks › P5 – W… › Copier/regénérer l'adresse », la coller dans `CONFIG.WEBHOOKS` de `index.html`, pousser : Vercel remet le site en ligne en une minute, l'ancienne adresse ne mène plus nulle part.

## 3. Ce qui est protégé, et comment

| Menace | Protection | Où | Pourquoi ce choix (une phrase) |
|---|---|---|---|
| Vol de la clé Airtable | Aucune clé dans le site ; jeton Airtable stocké dans Make, limité à la base Projet 5 | Make, connexion 13574773 | Ce qui n'est pas dans le site ne peut pas être volé depuis le site. |
| Lire le dossier de quelqu'un d'autre | N° de dossier **et** e-mail exigés ; **même message** si l'un des deux est faux | W3, W4, site | Le N° seul se devine (DLP-0001, 0002…) ; l'e-mail, lui, est connu du seul candidat. |
| Deviner N° + e-mail par essais successifs | Limite d'essais : site (pause 1 min après 5 échecs) + Make (5 échecs par heure, voir §4) | `index.html`, W3/W4 | Le site ralentit l'humain ; Make arrête le robot, car on ne peut pas le contourner. |
| Trop en dire au candidat | W3 ne renvoie que prénom, intitulé, statut, étape, RDV, créneaux libres, pièces manquantes ; jamais téléphone, score, présélection, motif, note interne | W3 | Minimisation RGPD : on renvoie ce qui sert à l'écran « Mon suivi », rien de plus. |
| Modifier une recherche Airtable (injection de formule) | Make retire les apostrophes, met le N° en majuscules et l'e-mail en minuscules avant chaque recherche ; W4 n'accepte qu'un identifiant `rec` + 17 caractères | W3, W4 | L'apostrophe est le seul caractère qui pourrait sortir du texte d'une formule Airtable. |
| Code malveillant renvoyé dans une page (XSS) | Toute donnée venue de Make passe par la fonction `esc()` avant d'être affichée | `index.html` | Un prénom saisi `<script>` s'affiche comme du texte, il n'est jamais exécuté. |
| Robots qui remplissent le formulaire | Champ piège `site_web` invisible : s'il est rempli, rien n'est envoyé | `index.html` | Un humain ne le voit pas, un robot simple remplit tous les champs. |
| Réserver sans invitation, ou deux fois le même créneau | Make relit « Peut réserver » et « Disponibilité », puis contre-vérifie après écriture | W4 | Seul un humain invite ; la disponibilité vient d'Airtable, jamais du site. |
| Fichier piégé ou énorme | PDF seulement (en-tête `%PDF`), 2 Mo maximum, vérifié par le site **et** par Make | site + W2 | Le site aide le candidat ; Make protège la base même si on l'appelle sans le site. |
| Données dans l'adresse de la page | Seul le N° de dossier peut y figurer (`#/suivi?n=DLP-0012`) ; jamais l'e-mail ni le nom | `index.html`, e-mails S5 | L'adresse finit dans l'historique, les favoris et les captures d'écran ; le N° seul ne suffit pas pour ouvrir un dossier. |
| Données gardées dans le navigateur | Mode connecté : **rien** (ni localStorage, ni cookie) ; N° + e-mail de « Mon suivi » gardés en mémoire jusqu'à la fermeture de l'onglet | `index.html` | Sur un ordinateur partagé, le candidat suivant ne retrouve rien. |
| Site trouvé par Google | `<meta name="robots" content="noindex">` + en-tête `X-Robots-Tag: noindex, nofollow` | `index.html`, `vercel.json` | Un cas fictif ne doit pas apparaître dans les résultats de recherche comme un vrai portail. |
| Site affiché dans un cadre piégé (clickjacking) | En-tête `X-Frame-Options: DENY` | `vercel.json` | Personne ne peut afficher le portail sous un faux site pour faire cliquer le candidat. |
| Recruteur qui voit trop | Droits par rôle (chargé : ses familles ; manager terrain : ses entretiens sans score) | Interfaces Airtable, dictionnaire §3 | Besoin d'en connaître : chacun voit ce que son poste demande. |
| Refus automatique | Le filtre trie et signale, il ne refuse jamais ; refus et invitation = clic humain | Airtable, S5 | Une décision qui touche une personne reste humaine (RGPD art. 22). |
| Effacement de traces | Journal écrit par Make en ajout seulement, jamais modifié | Airtable, Make | On sait toujours qui a fait quoi, y compris Make. |
| Conservation trop longue | Purge S6 : 12 mois sans nouvelle candidature, puis suppression (entretiens → candidatures et CV → candidat) | Make S6 | Pas de webhook sur S6 : personne de l'extérieur ne peut déclencher une suppression. |

## 4. Limite d'essais sur « Mon suivi » (E12)

**Côté site (fait, `index.html`)** : après **5 recherches « Dossier introuvable » d'affilée**, le bouton « Voir mon dossier » se bloque **1 minute** avec un compte à rebours (« Patientez 42 s ») ; aux 2 derniers essais, le site prévient (« Encore 1 essai avant une pause d'une minute »). Un dossier trouvé remet le compteur à zéro. Une panne de Make ne compte pas.
- *Pourquoi 1 minute* : assez pour casser un essai automatique rapide, assez court pour ne pas punir un candidat qui s'est trompé de lettre.
- *Pourquoi en mémoire et pas dans le navigateur* : la règle « rien dans localStorage en mode connecté » passe avant ; recharger la page remet le compteur à zéro, et c'est assumé, car **le vrai verrou est dans Make**.
- *Si Make répond `TROP_ESSAIS`* : le site affiche « Trop d'essais – réessayez dans une heure » et bloque aussi son bouton 1 minute.
- Fonctionne aussi en démo (`?demo=1`) pour le montrer au jury ; avec `?panne=1`, rien n'est compté.

**Côté Make (fait le 03/12, W3 et W4)** : un magasin de données **« P5 – Essais suivi »** (id 282631, structure 739830, 1 Mo) compte les échecs par **N° de dossier** et par **e-mail**. L'e-mail n'y est enregistré que sous forme d'empreinte SHA-256, jamais en clair. Clés : `N:DLP-0002:2026120309` et `E:<empreinte>:2026120309`, où la fin est l'**heure en cours** (heure de Paris).
- Juste après la réception, Make lit les deux compteurs. Si l'un vaut **5 ou plus**, il répond `{ok:false, code:"TROP_ESSAIS"}` **sans interroger Airtable**.
- Sur la route INTROUVABLE, Make ajoute 1 aux deux compteurs (après avoir répondu au site, donc sans le ralentir).
- W3 et W4 utilisent **les mêmes clés** : les essais ratés se cumulent entre suivi et réservation.
- Si le magasin de données ne répond pas, Make **laisse passer** la recherche, pour ne pas bloquer un vrai candidat à cause d'une panne du compteur.
- *Pourquoi compter par N° ET par e-mail* : par N°, on bloque celui qui essaie des e-mails sur un dossier ; par e-mail, celui qui connaît une adresse et essaie DLP-0001, 0002… (les N° se suivent).
- *Pourquoi une empreinte* : le compteur n'a pas besoin de connaître l'adresse, seulement de la reconnaître (minimisation).
- *Pourquoi « l'heure en cours » dans la clé* : le compteur repart à zéro tout seul à chaque heure, sans calcul de date ni module de nettoyage. Limite assumée : 5 essais à 14 h 59 puis 5 à 15 h 00 restent possibles, soit 10 au maximum en une minute, ce qui reste très loin des milliers d'essais qu'il faudrait pour deviner un dossier.
- *Pourquoi un succès n'efface pas le compteur* : c'est plus simple (pas de modules en plus) et le blocage tombe de lui-même à l'heure suivante ; le site, lui, remet son propre compteur à zéro dès que le dossier est trouvé.
- Coût : +2 opérations par appel (lecture des compteurs), +2 en cas d'échec (écriture). Un appel bloqué coûte 4 opérations au lieu de 13.
- Les anciennes clés restent dans le magasin (quelques octets chacune) : on peut le vider à la main dans Make (Data stores › P5 – Essais suivi), par exemple avant la démo.

**Tests du 03/12 (vrais appels à Make, rien d'écrit dans Airtable)** :

| Test | Résultat |
|---|---|
| W3, DLP-0002 + bon e-mail (compteur vide) | dossier trouvé (la clé absente ne bloque pas le scénario) |
| W3, DLP-0002 + 5 e-mails faux, puis le bon e-mail | 5 × INTROUVABLE, puis **TROP_ESSAIS** |
| W3, DLP-0005 + e-mail d'Inès pendant ce blocage | dossier trouvé (seul le dossier visé est bloqué) |
| W3, un même e-mail sur DLP-9991 à 9996 | 5 × INTROUVABLE, puis **TROP_ESSAIS** (blocage par e-mail) |
| W4, DLP-0002 bloqué par les essais W3 | **TROP_ESSAIS** (compteur commun) |
| W4, DLP-0005 non invitée / créneau mal formé | NON_INVITE / INVALIDE (les contrôles d'origine marchent toujours) |
| W4, 5 e-mails faux sur DLP-9997, puis un 6ᵉ | 5 × INTROUVABLE, puis **TROP_ESSAIS** |
| Site en ligne, Mon suivi, DLP-0002 bloqué | « Trop d'essais… Réessayez dans une heure » + « Patientez 56 s » |
| Remise en état | 18 clés de test supprimées, magasin vide, DLP-0002 de nouveau consultable (« Entretien proposé », créneaux libres) |

**Réservation réussie rejouée le 03/12 (accord de Nadine)**, depuis le site en ligne, sur DLP-0002, créneau du 10/12 à 11:00 : « C'est réservé ! » ; exécution W4 réussie (19 opérations, 6,9 s) ; Journal « Créneau réservé » (Candidat) + 2 « E-mail envoyé » (candidat et recruteur, vers la boîte de test). Remise en état : entretien passé en « Annulé », DLP-0002 Statut et Dernier statut notifié = « Entretien proposé » ; W3 relu : étape 3, 3 créneaux libres dont le 10/12 à 11:00.

**Démontrer au jury** : `?demo=1`, « Mon suivi », DLP-0002 + 5 e-mails faux → pause ; puis expliquer que Make fait la même chose côté serveur.

## 5. Vérifications du 03/12 (E12)

| Point | Comment vérifié | Résultat |
|---|---|---|
| Champ piège anti-robot | Lecture du code : `site_web` hors écran (`left:-9999px`), `tabindex="-1"`, `autocomplete="off"`, `aria-hidden="true"` ; s'il est rempli, `return` avant tout envoi ; jamais envoyé à Make | ✅ |
| Rien de personnel dans l'adresse | Routes du site : `#/`, `#/offre/REF`, `#/postuler/REF`, `#/suivi?n=N°`, `#/donnees` ; les formulaires sont créés par le script et envoyés en POST (corps JSON), jamais en GET ; lien des e-mails S5 = `#/suivi?n=` seulement. De plus, la partie après `#` n'est jamais envoyée au serveur. | ✅ |
| Rien dans localStorage en mode connecté | Navigateur, mode « Connecté à Make · 4/4 », après chargement des offres et passage sur « Mon suivi » : localStorage vide, sessionStorage vide, aucun cookie. En `?demo=1` : seule la clé `magicTalents.demo.v2` (dossiers fictifs, jamais le contenu d'un CV), effacée par « Réinitialiser la démo » | ✅ |
| noindex | `<meta name="robots" content="noindex">` présent ; en-tête `X-Robots-Tag` ajouté par `vercel.json` (à contrôler en ligne après le push) | ✅ |
| Limite d'essais site | `?demo=1` : 5 e-mails faux sur DLP-0002 → « Patientez 60 s » ; bon e-mail pendant la pause → ignoré ; retour sur la page pendant la pause → toujours bloqué ; après 60 s → dossier affiché, compteur à 0 ; `?demo=1&panne=1` : 6 pannes → aucun blocage | ✅ |
| Non-régression démo | `?demo=1` : réservation DLP-0002 → « C'est réservé ! » | ✅ |

## 6. Limites assumées (et ce qu'on ferait dans un vrai portail)

| Limite | Pourquoi on l'accepte ici | Dans un vrai portail |
|---|---|---|
| Les URLs de webhooks sont publiques ; quelqu'un peut appeler Make sans passer par le site (et donc sans le champ piège) | Make revérifie tout ; le pire est du spam, qui coûte des opérations Make | Un captcha respectueux de la vie privée (ex. Friendly Captcha) vérifié par Make, ou un petit serveur intermédiaire |
| Pas de limite d'appels par adresse IP | Make ne la fournit pas simplement ; le compteur par N° et par e-mail couvre le risque principal (deviner un dossier) | Pare-feu applicatif (WAF) devant les webhooks |
| Le compteur d'essais du site repart à zéro au rechargement | Règle « rien stocké en mode connecté » ; le verrou réel est dans Make | Inchangé : le verrou doit toujours être côté serveur |
| Quelqu'un peut bloquer 1 h la recherche d'un dossier en tapant 5 fois faux | Le candidat garde ses e-mails et peut écrire à l'équipe ; c'est le prix de la protection | Lien de connexion envoyé par e-mail (« lien magique ») au lieu de N° + e-mail |
| N° + e-mail ne valent pas un mot de passe | Pas de compte candidat, choix de simplicité ; on ne montre que l'avancement, aucune donnée sensible | Compte candidat ou lien magique à usage unique |
| Polices Google Fonts chargées depuis Google (l'adresse IP du visiteur part chez Google) | Polices gratuites de la charte ; site fictif | Héberger les polices avec le site |
| CV transmis en base64 dans le JSON, stocké dans Airtable | Choix documenté (dictionnaire §5, option A) ; HTTPS de bout en bout | Stockage de fichiers dédié avec liens à durée limitée |
| Pas de vrais comptes recruteurs séparés (cas fictif, une seule personne) | Accès par rôle expliqué à l'oral (`espace-recruteur.md` §8.6) | Un compte par recruteur, partage par Interface |

## 7. Adresse Gmail de Nadine dans le dépôt public (décision du 03/12)

- **Constat** : l'adresse Gmail personnelle apparaissait dans `CLAUDE.md`, `docs/recette.md` et `docs/scenarios-make.md`. Ce n'est pas un secret (ce n'est pas un mot de passe), mais c'est une donnée personnelle visible de tous.
- **Décision de Nadine : option (b)**. Dans les versions actuelles, l'adresse est remplacée par « boîte Gmail de Nadine » ou « boîte de test de Nadine (alias « +p5test ») ». L'adresse exacte reste réglée dans Make (`boiteTest`, connexion Gmail 12778212), là où elle sert.
- **Limite assumée** : l'historique Git garde les anciennes versions. Le réécrire serait irréversible et risqué avant la soutenance (option c écartée). *Phrase jury : « j'ai appliqué la minimisation à mes propres données ; effacer l'historique se ferait après la soutenance, en connaissance de cause. »*
