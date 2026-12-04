# Fiche « Où chercher » – Magic Talents (E17, 04/12/2026)

Une panne pendant la démo : je ne devine pas, je suis le chemin de la donnée, **dans l'ordre**.
*Pourquoi cet ordre : c'est le trajet de la donnée (site → Make → Airtable → e-mail). Je m'arrête au premier endroit où elle n'est pas passée : la panne est juste avant.*

## Les 4 endroits, et ce qu'on y lit

| N° | Endroit | Comment l'ouvrir | Ce que j'y lis |
|---|---|---|---|
| 1 | **Le site** | Badge du pied de page, puis **F12** → onglet **Console**, puis onglet **Réseau** (filtre `hook`) | Badge « Connecté à Make · 6/6 » (sinon : mode démo ou URL vide). Console : `[Panne A1]` si un statut est inconnu. Réseau : la demande partie vers `hook.eu1.make.com`, et la **réponse** de Make (`{ok:false, code:…}` ou « Accepted »). |
| 2 | **L'historique Make** | make.com → dossier « P5 – Magic Talents » → le scénario → onglet **History** | Le scénario est-il **ON** ? A-t-il tourné à l'heure du clic ? Vert (succès) ou rouge (erreur, avec le module en faute) ? La **file d'attente** du webhook (demandes en attente = scénario éteint). |
| 3 | **Airtable** | Interface « Magic Talents – Espace recruteur » → Fiche dossier ; ou la base, table Candidatures | Statut, **Dernier statut notifié**, Présélection, CV, Peut réserver, entretiens liés. |
| 4 | **Le Journal** | Airtable → table Journal, vue « Journal _ Derniers événements » (ou l'historique dans la Fiche dossier) | Chaque étape écrite par Make : Candidature reçue, CV lu, E-mail envoyé, **Erreur** (avec le message de Make). |

Rappel : W2, W3, W4, W5, W6 sont des **webhooks** (ils tournent tout seuls dès que le site appelle) ; **S5** ne tourne que par « Exécuter une fois » ; **S6** est désactivé jusqu'après la soutenance ; **R0** se lance à la main.

---

## La frise ne bouge pas (après un clic CV LU / INVITER / RETENU / NON RETENU)

1. **Site** : « Voir mon dossier » relancé ? (la frise ne se met pas à jour toute seule). F12 → Réseau : la réponse de W3 contient-elle le nouveau `statut` et `etape` ?
2. **Airtable** : le Statut du dossier a-t-il vraiment changé ? Le bouton a une confirmation : si on l'a annulée, rien n'a changé.
3. **Console** : `[Panne A1] Statut inconnu…` → le libellé n'est pas un des 7 exacts (tiret long « – »). Corriger le libellé dans Airtable (panne n° 2 de `pannes.md`).
4. **Make** : W3 est-il ON ? Si non : « Service momentanément indisponible » (panne n° 1).

La frise vient de la formule « Étape de suivi » ; **S5 n'est pas nécessaire pour la frise**, seulement pour l'e-mail.

## La candidature n'arrive pas (pas de N° de dossier)

1. **Site** : quel message ? « Une information est incomplète » = `INVALIDE` ; « Fichier refusé » = `FICHIER_TYPE` (pas un PDF) ; « Fichier trop lourd » = plus de 2 Mo ; « Candidature déjà en cours » = `DOUBLON` (même e-mail + même offre) ; « Cette offre vient d'être fermée » = `OFFRE_FERMEE` ; « Le service met trop de temps » = plus de 20 s ; « Service momentanément indisponible » = Make injoignable. F12 → Réseau → réponse de W2.
2. **Make** : W2 ON ? History : dernière exécution rouge ? quel module ?
3. **Airtable** : vue « Candidatures _ Panne W2 » (Statut = Candidature envoyée) : un dossier créé à moitié (le CV n'a pas pu être déposé) apparaît ici, comme DLP-0009.
4. **Journal** : ligne « Erreur » de W2 avec le message exact.

## Pas d'e-mail

1. **Quel e-mail ?** Accusé de réception = W2 ; dossier complet = W6 ; CV lu / invitation / décision = **S5** ; rendez-vous = W4.
2. **Pour S5** : a-t-on cliqué **« Exécuter une fois »** après le clic recruteur ? (c'est le cas le plus fréquent). Dans Airtable, si Statut = Dernier statut notifié, S5 pense qu'il n'y a rien à envoyer.
3. **Make** : History du scénario → le module Gmail est-il vert ? Une connexion Gmail expirée donne une erreur sur ce module (reconnecter « Nadine's Gmail connection », 12778212).
4. **Journal** : ligne « E-mail envoyé » présente ? Si oui, Make a envoyé : chercher dans la **boîte de test** (alias « +p5test », objet « [Démo] »), dossier Promotions ou Spam. Les adresses `@example.com` ne reçoivent jamais rien : c'est voulu.

## Le chatbot ne répond pas (ou bandeau « Mode simplifié »)

1. **Site** : le bandeau « Mode simplifié » est **normal** si l'IA met plus de 15 s, si Make répond `mode: simplifie` ou avec `?panne=1` / `?demo=1` : les réponses viennent alors de la FAQ embarquée, avec le même refus des questions discriminatoires. Ce n'est pas une panne à corriger devant le jury : c'est le plan B qui marche.
2. **F12 → Réseau** : réponse de W5 ? « Scenario failed » = erreur dans Make.
3. **Make** : W5 ON ? Attention : W5 se **désactive seul après 3 erreurs d'affilée**. History : module de l'agent IA en erreur (crédits IA, connexion 11702829) ?
4. **Journal** : ligne « Erreur » de W5 si l'IA est tombée.

## Aucun créneau proposé / réservation impossible

1. **Bon dossier ?** Seul **DLP-0002** (karim.haddad@example.com) peut réserver au départ, et DLP-0005 après le clic INVITER (+ S5). « Réservation impossible » = `NON_INVITE` : le statut n'est pas « Entretien proposé ».
2. **Airtable** : Peut réserver = Oui ? Table Créneaux : la même offre que le dossier a-t-elle des créneaux **Libres** dans le futur ? (ACC : 3, RES : 3, HOT : 2 au départ). Un créneau passé ou déjà « Confirmé » n'est plus proposé.
3. **Répétition précédente** : un entretien « Confirmé » laissé par la répétition bloque le créneau → lancer **R0**.
4. « Ce créneau vient d'être réservé » = `CRENEAU_PRIS` : choisir un autre créneau (la liste se met à jour).
5. **Make** : W3 (liste des créneaux) et W4 (réservation) ON ?

## « Aucun dossier ne correspond » dans Mon suivi

1. N° **et** e-mail exacts (même message si l'un des deux est faux : c'est voulu, sécurité). Les e-mails de démo sont dans le README.
2. Le dossier existe-t-il encore ? (supprimé par R0 s'il n'était pas protégé et en `@example.com`.)
3. « Trop d'essais » = 5 échecs dans l'heure (`TROP_ESSAIS`) → lancer **R0** (il vide le compteur « P5 – Essais suivi ») ; côté site, attendre 1 minute ou recharger la page.

## « Service momentanément indisponible » partout

1. **Make** : un ou plusieurs scénarios **OFF** (vécu le 03/12). Les rallumer **un par un** (W1, W2, W3, W4, W5, W6, S5 ON ; **S6 OFF**). Vider d'abord leur file d'attente (demandes vides de robots).
2. **Réseau** : réponse « Accepted » au lieu d'un JSON = scénario éteint.
3. Plus de crédits Make ? (compteur remis à zéro le 06/12 à 10 h 35 ; une répétition coûte < 100 opérations).

## Les offres ne s'affichent pas

1. **Make** : W1 ON ?
2. **Airtable** : les 3 offres sont-elles « Ouverte » **et** « Exigences validées » cochée ? (sinon « ⛔ Bloquée » dans Étape offre, et absente du site).

## Le complément de CV (W6) est refusé

« Le délai de 8 jours est dépassé » = `DELAI_DEPASSE` (DLP-0001 après le 08/12 à 14 h 35 : **c'est la démo prévue**) ; « Votre dossier est déjà complet » = `RIEN_A_COMPLETER`. Sinon, même chemin que « la candidature n'arrive pas ».

## R0 (remise à zéro) a échoué

1. **Make** : R0 → History → module rouge. R0 s'arrête **au premier problème** (rien n'est modifié après).
2. **Journal** : ligne « Erreur » qui commence par « R0 Remise à zéro – … » avec la cause.
3. Corriger, puis relancer R0 : il ne refait que ce qui reste à faire (il peut tourner deux fois sans risque).
4. À la main si besoin : `docs/kit-demo/avant-scene.md`, § « Si R0 ne marche pas ».

---

*Phrase jury : « Je ne cherche pas au hasard : je suis le trajet de la donnée, du site jusqu'à l'e-mail, et je m'arrête là où elle n'est pas passée. Le Journal me dit ce que Make a fait, l'historique Make me dit ce qu'il n'a pas pu faire. »*
