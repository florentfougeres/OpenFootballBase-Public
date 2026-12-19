# OpenFootballBase

**English** · [Français](README.fr.md)

OpenFootballBase is an open football database: clubs, squads, results, transfers and player careers, built from Wikipedia and Wikidata across several languages, with a website to explore it.

This repository is the public face of the project. It holds **no code**:

- **The website** is published from here on GitHub Pages.
- **The data** is in the [latest release](../../releases/latest): one archive of Parquet files with a `manifest.json` and a data dictionary (`SCHEMA.md`). Only the latest release is kept here.

The source code of the website and of the data pipeline is in private repositories. This repository's [workflow](.github/workflows/deploy.yml) reads them with a read-only token, builds the site, publishes it and publishes the data.

## Licences

- **Code**: [MIT](LICENSE).
- **Data**: a mix of open sources, each kept under its own licence.
  - Derived in large part from Wikipedia: **CC BY-SA 4.0**, with attribution to Wikipedia contributors.
  - Match results and details read from the [OpenFootball](https://github.com/openfootball) project: **CC0** (public domain).
  - German match details (date, kick-off time, ground, attendance, scorers) completed from [OpenLigaDB](https://www.openligadb.de/): **ODbL 1.0**, with attribution to the OpenLigaDB contributors and share-alike. The matches concerned carry `detail_source = openligadb` in the `match` table; those rows are shared under the [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/).
- **Logos and photos** are Wikimedia images, and logos are often not free: they are displayed for illustration only and are not part of the data licence.
