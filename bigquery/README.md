# Try SQL on the NYU datasets

[Course home](../) · [Video tour of a database](https://www.youtube.com/watch?v=pyBN57RvmBE) · [Practice questions](../question-bank/by-topic.md)

How can a list of ten movies grow beyond ten rows without adding a single
movie? Run the first two queries in order and watch the movie IDs.

## Open BigQuery

1. Sign in to [BigQuery](https://console.cloud.google.com/bigquery) and select a project where you can run queries. If you are starting from scratch, try the [BigQuery sandbox](https://cloud.google.com/bigquery/docs/sandbox).
2. Browse the [`nyu-datasets` project](https://console.cloud.google.com/bigquery?p=nyu-datasets&page=project) or open a dataset below. You can star the project to find it again.
3. Open a SQL editor in **your own project** and paste one example at a time. Keep `nyu-datasets` in the table names. It tells BigQuery where the data lives. Your project runs the query.

Check the estimated bytes before you click **Run**. `LIMIT 10` keeps the output short, but BigQuery may still scan the entire columns you selected.

| Open in BigQuery | What to look for | Diagram |
|---|---|---|
| [IMDb](https://console.cloud.google.com/bigquery?p=nyu-datasets&d=imdb&page=dataset) | Follow a movie ID from a title to its genres, cast, and directors. | [IMDb schema](../schemas/imdb-schema.md) |
| [Facebook](https://console.cloud.google.com/bigquery?p=nyu-datasets&d=facebook&page=dataset) | Compare the number of recorded favorites with the number of people who listed them. | [Facebook schema](../schemas/facebook-schema.md) |
| [Music](https://console.cloud.google.com/bigquery?p=nyu-datasets&d=music&page=dataset) | Follow a track from an album to its play events and listeners. | [Music schema](../schemas/music.md) |
| [CarConnect](https://console.cloud.google.com/bigquery?p=nyu-datasets&d=carconnect_teaching&page=dataset) | Trace one fictional car through listings and sales using its VIN. | [CarConnect schema](../schemas/carconnect_teaching.md) |
| [Citi Bike](https://console.cloud.google.com/bigquery?p=nyu-datasets&d=citibike&page=dataset) | Open `m_dataset` and use the **Schema** and **Preview** tabs to work out what a row represents. | [Table](https://console.cloud.google.com/bigquery?p=nyu-datasets&d=citibike&t=m_dataset&page=table) |

[Try the Fall 2026 assignments](../offerings/2026-fall/) for exercises using all five datasets.

## 1. Build a shortlist of movies

A film club wants ten highly rated titles from 1996. What breaks a tie in the ratings?

```sql
SELECT id, name, rating
FROM `nyu-datasets.imdb.movies`
WHERE year = 1996 AND rating IS NOT NULL
ORDER BY rating DESC, id
LIMIT 10
```

**Try it.** Change the year. Then put `name` before `id` in the sort order.
Does that change which titles make the cut?

[Watch the filtering lesson](https://www.youtube.com/watch?v=gcym62xq8FI) · [Selection notebook](../module2/B-Selection_Queries.ipynb)

## 2. Add genres to the same shortlist

The club wants to print every genre on each film's program entry. The
`WITH` clause gives the previous result a name so we can join it to another table.

```sql
WITH shortlist AS (
    SELECT id, name, rating
    FROM `nyu-datasets.imdb.movies`
    WHERE year = 1996 AND rating IS NOT NULL
    ORDER BY rating DESC, id
    LIMIT 10
)
SELECT s.id, s.name, s.rating, g.genre
FROM shortlist AS s
LEFT JOIN `nyu-datasets.imdb.movies_genres` AS g
    ON s.id = g.movie_id
ORDER BY s.rating DESC, s.id, g.genre
```

**Try it.** Count distinct IDs and compare that number with the number of rows.
What could go wrong if you moved `LIMIT 10` to the end? Why keep a title
whose genre is missing?

[Watch the outer joins lesson](https://www.youtube.com/watch?v=YxsXj47MW_E) · [Joins notebook](../module3/C-Join_Queries.ipynb)

## 3. Count people and entries separately

Suppose the club wants music for a screening. Which entries appear on the
most profiles in the Facebook sample?

```sql
SELECT Music,
       COUNT(*) AS entries,
       COUNT(DISTINCT ProfileID) AS profiles
FROM `nyu-datasets.facebook.FavoriteMusic`
WHERE Music IS NOT NULL AND TRIM(Music) <> ''
GROUP BY Music
ORDER BY profiles DESC, Music
LIMIT 10
```

**Try it.** Group by `LOWER(TRIM(Music))` and use the same expression in the
`SELECT` list with the alias `music_label`. Use that alias to break ties.
Which spellings now count together? Which ones still need human judgment?

[Watch the GROUP BY lesson](https://www.youtube.com/watch?v=3HfICr3G2gc) · [Aggregation notebook](../module4/D-SQL_Aggregation_Queries.ipynb)
