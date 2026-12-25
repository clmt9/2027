# Planner 2027

Planner personnel en HTML/CSS/JavaScript, conçu pour être hébergé gratuitement avec GitHub Pages et utilisé depuis Safari sur iPhone.

## Mise en ligne sur GitHub Pages

1. Crée un dépôt GitHub public, par exemple `planner-2027`.
2. Décompresse cette archive.
3. Envoie **tout le contenu** du dossier à la racine du dépôt. Le fichier `index.html` doit être directement à la racine.
4. Dans GitHub : **Settings → Pages**.
5. Dans « Build and deployment », choisis **Deploy from a branch**, puis `main` et `/ (root)`.
6. Enregistre et attends la publication. GitHub affichera l'adresse de ton site.

## Fonctionnalités

- Journal quotidien, tâches, priorités et score.
- Agenda hebdomadaire et événements.
- Objectifs annuels, roue de la vie et objectifs trimestriels.
- Suivi d'hydratation : 20 pressions de 10 cl, soit 2 litres, avec verre animé.
- Thème clair/sombre mémorisé sur l'appareil.
- Suivi financier : une facture marquée « Payée » crée automatiquement une dépense liée, déduite du solde. Repasser la facture à un autre statut annule cette dépense liée. La suppression de la facture supprime également cette dépense liée.
- Export et import des données au format JSON.

## Données et confidentialité

Les données sont conservées dans le stockage local du navigateur (`localStorage`) sur l'appareil. Elles ne sont pas synchronisées entre appareils. Utilise régulièrement l'export JSON pour conserver une sauvegarde.

## Structure

- `index.html` : application complète.
- `.nojekyll` : évite le traitement Jekyll par défaut de GitHub Pages.
