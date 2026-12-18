# OpenFootballBase

[English](README.md) · **Français**

OpenFootballBase est une base de données ouverte de football : clubs, effectifs, résultats, transferts et carrières de joueurs, construite à partir de Wikipedia et de Wikidata dans plusieurs langues, avec un site pour l'explorer.

Ce dépôt est la vitrine publique du projet. Il ne contient **aucun code** :

- **Le site** est publié d'ici sur GitHub Pages.
- **Les données** sont dans la [dernière release](../../releases/latest) : une archive de fichiers Parquet avec un `manifest.json` et un dictionnaire de données (`SCHEMA.fr.md`). Seule la dernière release est gardée ici.

Le code du site et celui du pipeline de données sont dans des dépôts privés. Le [workflow](.github/workflows/deploy.yml) de ce dépôt les lit avec un jeton en lecture seule, construit le site, le publie et publie les données.

## Licences

- **Code** : [MIT](LICENSE).
- **Données** : issues en grande partie de Wikipedia, donc partagées sous **CC BY-SA 4.0** avec attribution aux contributeurs de Wikipedia.
- **Logos et photos** : images de Wikimedia, et les logos ne sont souvent pas libres : ils sont affichés à titre d'illustration et ne font pas partie de la licence des données.
