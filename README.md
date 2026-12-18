# OpenFootballBase

**English** · [Français](README.fr.md)

OpenFootballBase is an open football database: clubs, squads, results, transfers and player careers, built from Wikipedia and Wikidata across several languages, with a website to explore it.

This repository is the public face of the project. It holds **no code**:

- **The website** is published from here on GitHub Pages.
- **The data** is in the [latest release](../../releases/latest): one archive of Parquet files with a `manifest.json` and a data dictionary (`SCHEMA.md`). Only the latest release is kept here.

The source code of the website and of the data pipeline is in private repositories. This repository's [workflow](.github/workflows/deploy.yml) reads them with a read-only token, builds the site, publishes it and publishes the data.

## Licences

- **Code**: [MIT](LICENSE).
- **Data**: derived in large part from Wikipedia, so shared under **CC BY-SA 4.0** with attribution to Wikipedia contributors.
- **Logos and photos** are Wikimedia images, and logos are often not free: they are displayed for illustration only and are not part of the data licence.
