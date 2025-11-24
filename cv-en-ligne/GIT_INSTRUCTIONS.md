Guide rapide — publier sur GitHub et GitHub Pages (PowerShell)

1) Initialiser le repo local

# depuis le dossier cv-en-ligne
git init
git add .
git commit -m "chore: initial project files"

2) Créer un repo distant sur GitHub
- Option A (interface web) : créer un repository nommé `cv-en-ligne` et suivre les instructions pour ajouter l'origine distante.
- Option B (GitHub CLI) : gh repo create <votre-utilisateur>/cv-en-ligne --public --source=. --remote=origin --push

3) Push sur main
git branch -M main
git remote add origin https://github.com/<votre-utilisateur>/cv-en-ligne.git
git push -u origin main

4) Créer les issues (numérotation suggérée)
# vous pouvez créer via l'interface web ou GitHub CLI
gh issue create --title "01-structure-html" --body "Créer la structure HTML sémantique"
gh issue create --title "02-style-header" --body "Styles pour l'en-tête"
gh issue create --title "03-style-aside" --body "Styles pour la colonne gauche"
gh issue create --title "04-style-content" --body "Styles pour la partie principale"
gh issue create --title "05-effets-dynamiques" --body "Effets hover pour items et photo"
gh issue create --title "06-responsive" --body "Tests et correctifs responsive"
gh issue create --title "07-readme" --body "Compléter README.md"

5) Branches et PRs (exemple pour la 01)
git checkout -b issue/01-structure-html
# faire les modifications
git add .
git commit -m "feat: structure HTML initiale"
git push -u origin issue/01-structure-html
# ouvrir PR (site web ou gh cli)
gh pr create --title "01-structure-html" --body "Implémentation de la structure HTML" --base main

6) Activer GitHub Pages
- Allez dans Settings > Pages sur GitHub
- Source: Branch main / folder: root
- Enregistrez et attendez le déploiement

Remarques
- Remplacez <votre-utilisateur> par votre nom d'utilisateur GitHub.
- Si vous n'avez pas `gh` (GitHub CLI), utilisez l'interface web pour créer repo, issues et PRs.
