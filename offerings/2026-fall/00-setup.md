# Assignment 0 · Set up BigQuery

[Fall 2026](README.md) · [BigQuery guide](../../bigquery/) · [Video lectures](../../videos.md)

Run a query against the NYU Citi Bike table from a project you control.

1. Sign in to [BigQuery](https://console.cloud.google.com/bigquery) and select a project where you can run queries. If you need a project, see the [BigQuery sandbox guide](https://cloud.google.com/bigquery/docs/sandbox).
2. Open [`nyu-datasets`](https://console.cloud.google.com/bigquery?p=nyu-datasets&page=project) and star it in Explorer. This shared project holds the data. Keep your own project selected for running queries.
3. Expand `citibike` and open [`m_dataset`](https://console.cloud.google.com/bigquery?p=nyu-datasets&d=citibike&t=m_dataset&page=table). Choose **Query** and enter the following GoogleSQL.

```sql
SELECT *
FROM `nyu-datasets.citibike.m_dataset`
LIMIT 1000
```

Check the estimated bytes before choosing **Run**. The limit caps how many
rows you see. BigQuery can still scan the full table.

**Check your setup.** Confirm that you can see both the result and the
starred project. For the original class exercise, the evidence was one
screenshot showing the query, results and starred project. Keep your account
details out of any screenshot you share.

**If Run is unavailable**, check the project selector, your permission to
run query jobs, and whether you have access through the sandbox or a project
with billing enabled. Check the backticks around the full table name and the
`*` after `SELECT`.

[Next · Design CarConnect](01a-carconnect.md)
