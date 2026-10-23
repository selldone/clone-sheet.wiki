# Exploring and Visualizing

Once your data is synced, you can browse it in Clone Sheet's own explorer, export it as CSV, or connect any SQL tool
to the database. This page covers the **Explore** and **Database** tabs, the explorer API and NocoDB.

## Explore tab

![Explorer View](https://raw.githubusercontent.com/selldone/clone-sheet/main/_doc/explorer.png)

1. Choose a table in **Select a table** (Categories, Products, Product Variants, Customers, Shop Data, Baskets or
   Basket Items).
2. Type in **Search** to filter rows. The search matches text columns of the table.
3. Click a column header to sort; click again to switch between ascending and descending.
4. Use the arrows to page through the results (20 rows per page). The record count is shown at the bottom.
5. Click **Export CSV** to download the rows on the current page as `<table>_export.csv`.

## Explorer API

The Explore tab reads data from a local endpoint you can also call yourself:

```text
GET http://localhost:3010/database/get-table-data/{key}?page=1&limit=100&search=&sortField=id&sortOrder=asc
```

| Parameter | Default | Description |
|---|---|---|
| `key` (path) | — | One of `categories`, `products`, `product-variants`, `customers`, `shop-data`, `baskets`, `basket-items`. Other names are rejected with `403`. |
| `page` | `1` | Page number. |
| `limit` | `100` | Rows per page. |
| `search` | — | Text to match (SQL `LIKE '%text%'`) in string columns. |
| `sortField` | `id` | Column to sort by. |
| `sortOrder` | `asc` | `asc` or `desc`. |

Response:

```json
{
  "success": true,
  "columns": ["id", "icon", "title", "..."],
  "rows": [{ "id": 1, "title": "..." }],
  "totalRecords": 120,
  "currentPage": 1,
  "totalPages": 2
}
```

## Database tab

The **Database** tab shows the details for connecting external tools that run in Docker:

| Setting | Value |
|---|---|
| SQL Host | `host.docker.internal` |
| SQL Port | `DB_PORT` from `.env` |
| Database | `DB_NAME` from `.env` |
| Example SQL address | `host.docker.internal:<port>/<database>` |

It also has **Clear All Data**, which empties the synced tables. See [Syncing Data](Syncing-Data#clearing-data).

## Visualizing data with NocoDB

[NocoDB](https://www.nocodb.com/) is an open-source database browser that gives your tables a spreadsheet-like view.

Set up NocoDB via Docker:

```bash
docker run -d \
  --name noco \
  -v "$(pwd)"/nocodb:/usr/app/data/ \
  -p 8080:8080 \
  nocodb/nocodb:latest
```

![Docker NocoDB](https://raw.githubusercontent.com/selldone/clone-sheet/main/_doc/docker-nocodb.png)

Open `http://localhost:8080`, create a data source, and set the SQL host to `host.docker.internal` and the port to
`3306` (or the correct port for your database). Use the username, password and database name from `.env`.

![NocoDB view](https://raw.githubusercontent.com/selldone/clone-sheet/main/_doc/nocodb-view.png)

## Other tools

Because the data lives in a standard MariaDB/MySQL database, you can connect any compatible client with the
credentials from `.env`:

| Goal | Examples |
|---|---|
| Dashboards | Power BI, Tableau, Google Data Studio |
| Accounting | QuickBooks, Xero or other accounting software |
| CRM | HubSpot, Salesforce |
| Custom code | SQL scripts, microservices, notebooks and ML pipelines |

See [Database Schema](Database-Schema) for the tables and example queries.

## Next steps

- [Database Schema](Database-Schema)
- [Syncing Data](Syncing-Data)
- [FAQ](FAQ)
