<!-- readme-explicatif-fr -->

# Supersede CSS · Gérer des styles à partir de tokens

Composer, prévisualiser et transporter des réglages de styles dans une installation WordPress.

*Version documentée sur la branche `main`, révision `a63ad467`.*

![Tableau de bord des réglages CSS sur un site WordPress de démonstration.](docs/readme/01-apercu.webp)

*Tableau de bord des réglages CSS sur un site WordPress de démonstration.* [Source](https://github.com/JLG-WOCFR-DEV/WP-Supersede-CSS/blob/a63ad467a601ce57dff26b98088b69b4f441bfed/supersede-css-jlg-enhanced/supersede-css-jlg.php)

## L’idée centrale

Les tokens donnent un nom stable aux valeurs de présentation. Le bloc de prévisualisation montre leur résultat et l’import/export transporte leur configuration.

## Suivre le code

- [`supersede-css-jlg-enhanced/supersede-css-jlg.php`](https://github.com/JLG-WOCFR-DEV/WP-Supersede-CSS/blob/a63ad467a601ce57dff26b98088b69b4f441bfed/supersede-css-jlg-enhanced/supersede-css-jlg.php)
- [`supersede-css-jlg-enhanced/blocks/token-preview/index.js`](https://github.com/JLG-WOCFR-DEV/WP-Supersede-CSS/blob/a63ad467a601ce57dff26b98088b69b4f441bfed/supersede-css-jlg-enhanced/blocks/token-preview/index.js)
- [`supersede-css-jlg-enhanced/src/Admin/Pages/ImportExport.php`](https://github.com/JLG-WOCFR-DEV/WP-Supersede-CSS/blob/a63ad467a601ce57dff26b98088b69b4f441bfed/supersede-css-jlg-enhanced/src/Admin/Pages/ImportExport.php)
- [`supersede-css-jlg-enhanced/src/Infra/Rest/ImportExportController.php`](https://github.com/JLG-WOCFR-DEV/WP-Supersede-CSS/blob/a63ad467a601ce57dff26b98088b69b4f441bfed/supersede-css-jlg-enhanced/src/Infra/Rest/ImportExportController.php)

## Stack technique

WordPress, PHP, JavaScript, CSS et routes REST pour certains échanges.

## Essayer

Créer un token dans un site de test, examiner son aperçu, puis exporter la configuration et la relire dans une seconde instance.

Installer ou copier le dossier du plugin sur un site WordPress de test, puis activer l’extension dans l’administration.

## Pour aller plus loin

- [Guide d’origine](README-GUIDE.md)
- [Tutoriel Nodevember de yapitw, modèle éditorial](https://github.com/yapitw/nodevember/blob/main/2026/day02-furniture-v3-corner/tutorial/README.md)
