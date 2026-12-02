# Recettes XML en PHP

Application PHP qui lit un dossier de recettes au format XML et les affiche dans une page web.
Réalisée dans le cadre du cours **Développement Web côté serveur** (CCNB).

## Fonctionnalités

- Lecture dynamique du dossier `xmlRecettes/` avec `scandir()`
- Filtrage des fichiers `.xml` et mise en forme des noms (ex. `boeuf_bourguignon.xml` → « boeuf bourguignon »)
- Affichage de la liste des recettes et d'une liste déroulante pour en choisir une

## Technologies

PHP 8, HTML5, XML

## Lancer le projet

1. Placer le dossier dans le répertoire web de WAMP/XAMPP (`www/` ou `htdocs/`).
2. Ouvrir `http://localhost/<dossier>/Recettes.php`.

## Auteure

Claira Cyntiche Nguemete
