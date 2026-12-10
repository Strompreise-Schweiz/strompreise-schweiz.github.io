# Strompreise Schweiz: hub repository

Tariff data of all utilities without day prices (dynamic tariffs), maintained by the
[Strompreise Schweiz](https://github.com/Strompreise-Schweiz) initiative. Each utility has one folder.
All logic lives in [`tariff-core`](https://github.com/Strompreise-Schweiz/tariff-core).

This repo is also the GitHub Pages site of the organization. It serves every utility under one domain,
including those with their own repo:

| What | URL |
|---|---|
| Every utility | [`https://data.strompreise-schweiz.ch/index.json`](https://data.strompreise-schweiz.ch/index.json) |
| One utility | `https://data.strompreise-schweiz.ch/<slug>/index.json` |
| Its current tariffs | `https://data.strompreise-schweiz.ch/<slug>/tariffs/current.json` |
| What is wrong with its data | `https://data.strompreise-schweiz.ch/<slug>/checks.json` |
| Status of all utilities | [`https://data.strompreise-schweiz.ch/status.html`](https://data.strompreise-schweiz.ch/status.html) |

The format is the VSE format with additional fields, see
[`SCHEMA.md`](https://github.com/Strompreise-Schweiz/tariff-core/blob/main/SCHEMA.md). Prices exclude VAT.


## VSE conformance

Whether the yearly tariff file each utility publishes follows the [OpenAPI definitions of the VSE](https://github.com/Strompreise-Schweiz/tariff-core/tree/main/schemas/vse).
Details in `utilities/<slug>/data/checks.json`. Add a row when adding a utility.

| Utility | VSE 1.0.0 | VSE 1.0.1 |
|---|---|---|
| [`elektrizitaetswerk-schmerikon`](utilities/elektrizitaetswerk-schmerikon/) | [![VSE 1.0.0](https://img.shields.io/endpoint?url=https%3A%2F%2Fdata.strompreise-schweiz.ch%2Felektrizitaetswerk-schmerikon%2Fbadges%2Fvse-1.0.0.json)](utilities/elektrizitaetswerk-schmerikon/data/checks.json) | [![VSE 1.0.1](https://img.shields.io/endpoint?url=https%3A%2F%2Fdata.strompreise-schweiz.ch%2Felektrizitaetswerk-schmerikon%2Fbadges%2Fvse-1.0.1.json)](utilities/elektrizitaetswerk-schmerikon/data/checks.json) |
| [`elektrizitaetswerk-wangen`](utilities/elektrizitaetswerk-wangen/) | [![VSE 1.0.0](https://img.shields.io/endpoint?url=https%3A%2F%2Fdata.strompreise-schweiz.ch%2Felektrizitaetswerk-wangen%2Fbadges%2Fvse-1.0.0.json)](utilities/elektrizitaetswerk-wangen/data/checks.json) | [![VSE 1.0.1](https://img.shields.io/endpoint?url=https%3A%2F%2Fdata.strompreise-schweiz.ch%2Felektrizitaetswerk-wangen%2Fbadges%2Fvse-1.0.1.json)](utilities/elektrizitaetswerk-wangen/data/checks.json) |

## Hub or own repo

A utility lives in exactly one place:

- **Here**, if it has no day prices. One workflow run publishes all of them.
- **In its own repo**, if it has day prices (dynamic tariffs) or maintains its data itself. Those
  repos are listed in [`repositories.json`](repositories.json), so the overall index includes them.

A utility can move between the two without any URL on `data.strompreise-schweiz.ch` changing.
See [`docs/decisions.md`](https://github.com/Strompreise-Schweiz/tariff-core/blob/main/docs/decisions.md).

## Structure

| Question | Place | Changed by |
|---|---|---|
| Where does the data come from? | `utilities/<slug>/config/source.json` | a person |
| What does a person change? | `utilities/<slug>/curation/<year>.json`, each change with a reason | a person |
| What is wrong with it? | `utilities/<slug>/data/checks.json` | GitHub Actions |
| What the utility publishes, unchanged | `utilities/<slug>/data/sources/` | GitHub Actions |
| All tariffs, repaired to VSE 1.0.1 and corrected | `utilities/<slug>/data/tariffs/<year>.json` | GitHub Actions |
| Details of the utility | `utilities/<slug>/data/supplier.json` and logo | a person |
| Utilities with their own repo | `repositories.json` | a person |

`customerGroups` in the yearly file says which tariffs belong together: `standard` is the basic supply of
a household, with electricity, grid, metering and regional fees. Only ids, nothing is summed.

The workflow "Update tariffs" downloads the yearly files weekly and after each change to `curation/`
or `config/`, and builds everything.

The folder name must equal `slug` in `config/source.json`, because it is part of the URL.

## Fixing the data

1. `utilities/<slug>/data/checks.json` lists what is wrong, per year, and the
   [status page](https://data.strompreise-schweiz.ch/status.html) shows it for every utility. `owner`
   says who has to act: `utility`, `project` or `none`.
2. Fix it in `utilities/<slug>/curation/<year>.json`, each change with a `reason`. The
   [table in tariff-core](https://github.com/Strompreise-Schweiz/tariff-core#what-a-person-does) says
   which entry fixes what.
3. Push or open a pull request. "Update tariffs" rebuilds `data/`. The file of the utility stays
   unchanged in `data/sources/`.

## Adding a utility

Create `utilities/<slug>/` with `config/source.json` and `curation/`, then follow
[`adding-organization.md`](https://github.com/Strompreise-Schweiz/tariff-core/blob/main/docs/adding-organization.md).
Corrections are welcome as pull requests.

## License

Tariff data is published under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/), as stated per
utility in `data_license`. Logos and brand names remain the property of their owners and are not covered.
