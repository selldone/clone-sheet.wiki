# Clone Sheet

![Selldone Clone Sheet — have your business data on your device](https://raw.githubusercontent.com/selldone/clone-sheet/main/_doc/banner-clone-sheet.jpg)

**Clone Sheet** copies your store's data from **Selldone® Business OS** into an SQL database (MariaDB or MySQL) on your
own machine or server. It is a small Node.js web app with a setup wizard, a one-click sync and a data explorer. Use the
cloned data for analytics, AI automation, accounting migrations or integrations with other software.

## Start here

- New here? Follow [Getting Started](Getting-Started) to install Clone Sheet and run your first sync.
- Want to know what is copied? Read [Syncing Data](Syncing-Data) and [Database Schema](Database-Schema).
- Ready to analyze? See [Exploring and Visualizing](Exploring-and-Visualizing).

## How it works

```text
Selldone shop ──(read-only token)──► Clone Sheet (Node.js, localhost:3010) ──► MariaDB / MySQL ──► BI tools, NocoDB, scripts
```

1. `node setup.js` connects to your database server, creates the database and tables, and starts the app.
2. In the app, you paste an access token and shop ID created on Selldone.
3. **Sync All Resources** downloads categories, products, variants, customers, shop data, baskets and basket items in
   batches and upserts them into local tables.
4. Later syncs only fetch records updated since the previous sync.

## Page map

| Page | What you'll learn |
|---|---|
| [Getting Started](Getting-Started) | Prerequisites, installation, setup wizard and the first sync. |
| [Setup and Configuration](Setup-and-Configuration) | Wizard fields, `.env`, ports, migrations and npm scripts. |
| [Syncing Data](Syncing-Data) | Token and scopes, synced resources, incremental sync, switching shops and clearing data. |
| [Database Schema](Database-Schema) | Every table and its main columns. |
| [Exploring and Visualizing](Exploring-and-Visualizing) | The Explore and Database tabs, CSV export, NocoDB and BI tools. |
| [FAQ](FAQ) | Common questions and troubleshooting. |

## Screens

| Sync data | Explore data |
|---|---|
| ![Sync Data](https://raw.githubusercontent.com/selldone/clone-sheet/main/_doc/sync.png) | ![Explorer View](https://raw.githubusercontent.com/selldone/clone-sheet/main/_doc/explorer.png) |

## Where it fits

Clone Sheet uses the same per-shop token link as the [ERP integration guide](https://github.com/selldone/erp) and
reads the shop-admin API. It is the opposite direction of the [Excel templates](https://github.com/selldone/excel):
Excel loads data into a shop, Clone Sheet copies data out of it.

[![Selldone open-source ecosystem](https://raw.githubusercontent.com/selldone/.github/main/profile/assets/selldone-ecosystem.jpg)](https://github.com/selldone#ecosystem)

## Related projects

| Project | Description |
|---|---|
| [ERP](https://github.com/selldone/erp) ([wiki](https://github.com/selldone/erp/wiki)) | Guide and demos to connect ERP software to Selldone shops. |
| [Excel](https://github.com/selldone/excel) ([wiki](https://github.com/selldone/excel/wiki)) | Excel templates for bulk import. |
| [Backoffice SDK](https://github.com/selldone/backoffice-sdk) ([wiki](https://github.com/selldone/backoffice-sdk/wiki)) | Admin API client for custom dashboards and integrations. |
| [Core](https://github.com/selldone/core) ([wiki](https://github.com/selldone/core/wiki)) | Shared models, types, enums and helpers. |

## Next steps

- [Getting Started](Getting-Started)
- [Repository on GitHub](https://github.com/selldone/clone-sheet)
- [All Selldone repositories](https://github.com/selldone)
