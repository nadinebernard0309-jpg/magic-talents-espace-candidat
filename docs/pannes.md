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
