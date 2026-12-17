# Databases for Business Analytics · Fall 2026

**NYU Stern · TECH-UB 26 · Panos Ipeirotis**

[Course home](../../README.md) · [Video lectures](../../videos.md) · [BigQuery guide](../../bigquery/) · [More practice](../../question-bank/by-topic.md)

How many cars are for sale? The answer depends on whether you count
vehicles, listings or transactions. Start by designing a marketplace,
then use its data to test what a query actually counts.

These exercises adapt the Fall 2026 Brightspace assignments for independent
practice. Work in order, or pick a question below. The SQL examples labeled
for review contain deliberate mistakes.

| Assignment | Question to investigate | Review |
| --- | --- | --- |
| [0 · Set up BigQuery](00-setup.md) | Can you query a table in someone else's project? | [Navigating a database](https://www.youtube.com/watch?v=pyBN57RvmBE) |
| [1a · Design CarConnect](01a-carconnect.md) | How do you preserve ownership history when two people buy a car together? | [Relationships and cardinalities](https://www.youtube.com/watch?v=ecDKgZ9giWs) |
| [1b · Read the Music database](01b-music.md) | Which columns identify a single track or play? | [Database diagrams](../../videos.md#1-read-a-database-diagram) |
| [2a · Select columns](02a-selection.md) | Which tracks have the shortest playing times? | [Selection and sorting](../../videos.md#2-explore-a-table-and-choose-columns) |
| [2b · Filter and verify](02b-verification.md) | Would you trust an AI assistant's list of inexpensive cars? | [Filters and missing data](../../videos.md#3-filter-rows-and-handle-missing-data) |
| [3 · Join tables](03-joins.md) | How can a query put the right track on the wrong album? | [Joins](../../videos.md#4-join-tables) |
| [4 · Aggregate](04-aggregation.md) | What changes when a report includes people with no activity? | [Aggregation](../../videos.md#5-count-group-and-compare) |
| [5 · Use subqueries](05-subqueries.md) | Whose activity belongs in the benchmark for an above-average listener? | [Module 5](../../module5/) |

## Working with the data

Use GoogleSQL in BigQuery. Run each query, save the SQL as text, and include
any evidence requested in the exercise. When reviewing a query, try to find a
specific record that would expose a mistake. For example, a car listed at
exactly the price limit can distinguish two plausible meanings of “under.”

Open the datasets directly in the [NYU collection](https://console.cloud.google.com/bigquery?p=nyu-datasets&page=project).

| Dataset | What you will investigate |
| --- | --- |
| [Citi Bike](https://console.cloud.google.com/bigquery?p=nyu-datasets&d=citibike&page=dataset) | Reading a table from a shared project |
| [CarConnect](https://console.cloud.google.com/bigquery?p=nyu-datasets&d=carconnect_teaching&page=dataset) | A fictional vehicle marketplace as of September 14, 2026 |
| [Music](https://console.cloud.google.com/bigquery?p=nyu-datasets&d=music&page=dataset) | Artists, albums, tracks, listeners and play events |
| [IMDb](https://console.cloud.google.com/bigquery?p=nyu-datasets&d=imdb&page=dataset) | Movie ratings and actor records |
| [Facebook](https://console.cloud.google.com/bigquery?p=nyu-datasets&d=facebook&page=dataset) | Aggregate counts of profiles and recorded music preferences |
