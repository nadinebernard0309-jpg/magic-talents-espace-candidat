# Journal des pannes

Chaque panne rencontrée : symptôme → diagnostic → correction. Sert pour la soutenance.

## 30/11 – « gh n'est pas reconnu » juste après l'installation
- **Symptôme** : `winget install --id GitHub.cli` affiche « Successfully installed », puis `gh auth login` répond « Le terme «gh» n'est pas reconnu… ».
- **Diagnostic** : l'installation a bien ajouté `C:\Program Files\GitHub CLI\` au PATH de Windows (la liste des dossiers où Windows cherche les programmes), mais une fenêtre PowerShell déjà ouverte garde l'ancienne liste.
- **Correction** : fermer et rouvrir PowerShell, ou recharger le PATH dans la fenêtre ouverte :
  `$env:Path = [Environment]::GetEnvironmentVariable("Path","Machine") + ";" + [Environment]::GetEnvironmentVariable("Path","User")`

## 30/11 – Les liens `#/…` ne marchent pas dans l'aperçu « fichier »
- **Symptôme** : en ouvrant `index.html` dans un aperçu qui le charge comme `data:`, cliquer une offre ne change pas de page et le stockage de démo est refusé.
- **Diagnostic** : ce type d'aperçu ne gère pas l'adresse `#/…` utilisée par le routeur, ni `localStorage`.
- **Correction** : tester via un vrai serveur web (ou en ligne sur Vercel). Le site reste utilisable sans stockage (les erreurs de stockage sont attrapées par le code).

## 01/12 – « DEPLOYMENT_NOT_FOUND » sur l'ancienne adresse Vercel
- **Symptôme** : après un `git push`, Vercel indique « Deployment has completed », mais `https://magic-talents-espace-candidat-espac.vercel.app/` répond 404 « DEPLOYMENT_NOT_FOUND ».
- **Diagnostic** : le domaine du projet avait été changé dans Vercel (Settings → Domains) pour l'adresse courte `magic-talents.vercel.app`. L'ancienne adresse n'était plus reliée à aucun déploiement. Le site, lui, était bien en ligne (onglet Deployments : « Ready », « Production »).
- **Correction** : utiliser la nouvelle adresse https://magic-talents.vercel.app/ et la mettre à jour dans le README et CLAUDE.md. Les adresses techniques (`…-ljba67qdd.vercel.app`, `…-git-….vercel.app`) demandent une connexion Vercel : elles ne sont pas faites pour le public.
- **Leçon** : quand on change un domaine, mettre à jour tout de suite les documents qui citent l'adresse.

## 01/12 – Champ créé par le connecteur, mais introuvable dans Airtable
- **Symptôme** : « Date limite de complément » vient d'être créé dans Candidatures (E02), mais Nadine ne le voit pas dans la table.
- **Diagnostic** : un champ ajouté par l'API (connecteur Claude ou Make) est **masqué** dans les vues qui existent déjà. Il existe bien (on le voit dans la liste des champs), il n'est juste pas affiché.
- **Correction** : l'afficher dans les vues utiles (« Grid view » et « Candidatures _ Dossiers incomplets »), à la main via « Champs masqués », ou par le connecteur. Vérification : la colonne affiche le 08/12/2026 pour les dossiers de démo.
- **Leçon** : après chaque création de champ, vérifier qu'il apparaît dans les vues où on en a besoin, surtout celles de l'Interface recruteur.
