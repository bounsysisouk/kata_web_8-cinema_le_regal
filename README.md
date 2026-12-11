# 🎬 Le Régal - Cinéma de quartier

Bienvenue sur le dépôt du projet **Le Régal**, une page web vitrine pour un cinéma de quartier. 

Ce projet a été réalisé dans le cadre d'un exercice d'apprentissage des bases du **HTML sémantique** et du **CSS**.

## 📝 Contenu de la page

La page est divisée en plusieurs sections sémantiques claires :
- **Le cinéma** : Présentation de l'établissement avec mise en valeur du nom.
- **Nos services** : Liste des équipements (4K, Dolby Atmos...) et étapes de réservation.
- **Nous trouver** : Adresse, contact email, lien externe et illustration.
- **Programme de la semaine** : Tableau récapitulatif des séances.
- **Réservation (Bonus)** : Formulaire accessible avec labels associés.

## 🛠️ Stack technique

- **HTML5** : Utilisation stricte des balises sémantiques (`<header>`, `<nav>`, `<main>`, `<section>`, `<footer>`, `<address>`, `<table>`, etc.).
- **CSS3** : Intégré dans une balise `<style>`.
- **Design** : 
  - Police système lisible et contenu centré (`max-width`).
  - Tableau stylisé avec `border-collapse`, zébrage (`nth-child(even)`) et effet au survol (`:hover`).
  - Responsive : Le tableau est enveloppé dans un conteneur avec `overflow-x: auto` pour le défilement mobile.

## 📂 Structure du projet

Le projet est contenu dans un seul fichier pour plus de simplicité :
- `index.html` : Contient la structure HTML et le style CSS.

## 🚀 Visualisation

Pour voir le résultat :
1. Clone ce dépôt.
2. Ouvre simplement le fichier `index.html` dans ton navigateur préféré.

---
*Note sur l'accessibilité : En commentaire à la fin du fichier HTML, une réflexion est incluse sur le bon usage de la balise `<table>` (données tabulaires vs mise en page).*