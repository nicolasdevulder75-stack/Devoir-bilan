# CV en ligne – GreenTech

## Description
Ce projet contient un CV en ligne au design GreenTech, centré sur une présentation claire, responsive et accessible.

## Objectifs pédagogiques
- Maîtriser la structure HTML5 sémantique.
- Utiliser Flexbox pour la mise en page.
- Appliquer des règles CSS avancées (effets au survol, responsive).
- Travailler le workflow Git (issues, branches, PR).

## Structure du projet
cv-en-ligne/
├── index.html
├── css/
│   └── style.css
├── fonts/
│   ├── Raleway-Regular.ttf
│   ├── Raleway-Bold.ttf
│   └── Raleway-Italic.ttf
├── img/
│   ├── photo.jpg
│   ├── favicon.ico
│   └── icons/
│       ├── linkedin.svg
│       ├── github.svg
│       └── twitter.svg
└── README.md

## Contenu de la page
- Header : photo cliquable, nom, titre, contact
- Aside : compétences, langues, qualités, centres d'intérêt
- Main : profil, formations, stages, expériences
- Footer : réseaux sociaux, date de mise à jour

## Identité graphique
- Palette :
  - Turquoise : #0097a7
  - Fond page : #e8e8e8
  - Fond colonne gauche : #f7f9fa
  - Texte : #333
- Polices : Lato (Google Fonts) pour les titres, Raleway (local via @font-face) pour le texte

## Effets dynamiques
- Hover .item : trait turquoise à gauche + fond #e0f7fa
- Hover photo : cursor zoom-in et légère augmentation (scale)
- Hover icônes : opacity 0.7

## Liens de contact
- Email : mailto:prenom.nom@example.com
- Téléphone : tel:+330600000000
- Adresse : lien Google Maps (ouvrir dans un nouvel onglet)

## Workflow GitHub recommandé
1. Créer repository `cv-en-ligne`.
2. Créer issues :
   - 01-structure-html
   - 02-style-header
   - 03-style-aside
   - 04-style-content
   - 05-effets-dynamiques
   - 06-responsive
   - 07-readme
3. Pour chaque issue : créer une branche `issue/NN-description`, faire des commits atomiques, ouvrir une PR, reviewer, merger sur `main`.

## Checklist finale
- [ ] HTML sémantique validé
- [ ] Styles sans inline CSS
- [ ] Polices ajoutées
- [ ] Images optimisées
- [ ] Responsive testé en <900px
- [ ] Accessibilité (alt, aria-labels)

## Auteur
Prénom Nom – nicolasdevulder75@gmail.com

**Dernière mise à jour : 23/10/2025**
