# Assignment 4 · Aggregation

[Fall 2026](README.md) · [Module 4](../../module4/) · [Aggregation videos](../../videos.md#5-count-group-and-compare)

What does one row represent before you group it? What is the denominator
afterward? Run each query in BigQuery and use the requested checks to
explain the numbers to someone reading your report.

Use [IMDb](https://console.cloud.google.com/bigquery?p=nyu-datasets&d=imdb&page=dataset),
[Music](https://console.cloud.google.com/bigquery?p=nyu-datasets&d=music&page=dataset)
and [Facebook](https://console.cloud.google.com/bigquery?p=nyu-datasets&d=facebook&page=dataset).
The three proposed queries below are for review and contain errors.

## 1. What do the counts measure?

Use `nyu-datasets.imdb.movies` to return one row with `total_movies`,
`rated_movies`, `distinct_rating_values` and `average_rating`. Choose the
appropriate forms of `COUNT` and `AVG`. Repeat with `WHERE rating IS NOT NULL`.

Show both rows. Explain which measures changed, which stayed the same and
why. Identify the denominator of `AVG(rating)`. Explain why
`COUNT(DISTINCT rating)` does not count distinct movies.

## 2. Summarize albums

Use `nyu-datasets.music.track`. Produce one row per album with at least
ten tracks, including tracks with missing lengths when deciding eligibility.
Return these columns.

- `artist_id` and `album_id`
- `track_count` and `tracks_with_known_length`
- `total_length`, `mean_length` and `sample_sd_length` for known lengths

Sort by unrounded total length descending, then artist ID and album ID
ascending. Explain why grouping on `album_id` alone could be unsafe. Write
a separate query that finds album IDs used by more than one artist.
Show an example or state that none were found, then say what the check
establishes. How could an album with ten or more tracks have a `NULL`
sample standard deviation?

## 3. Repair a listening report

Include **every registered user**, even those with no plays. Count each
repeated play separately and assume each play covered the whole track.
Report `user_id`, `play_count`, `plays_with_known_length` and
`known_listening_time`. Use the following rules for the last column.

| User activity | Required listening time |
| --- | --- |
| No play events | 0 |
| One or more plays, all lengths unknown | `NULL` |
| One or more known lengths | Sum known lengths, counting repeat plays |

An assistant proposes this query.

```sql
SELECT u.user_id,
       COUNT(*) AS play_count,
       COUNT(t.time) AS plays_with_known_length,
       SUM(t.time) AS known_listening_time
FROM `nyu-datasets.music.users` AS u
LEFT JOIN `nyu-datasets.music.tracks_played` AS p
    ON u.user_id = p.user_id
LEFT JOIN `nyu-datasets.music.track` AS t
    ON p.track_id = t.track_id
GROUP BY u.user_id
ORDER BY u.user_id;
```

Correct the counting, track matching and treatment of users with no plays.
Explain each correction. You may use `CASE` around aggregate expressions.

For one user with plays, count the events directly in `tracks_played`
before joining to `track`. Compare that count with your report and explain
what this tests. State whether any users have zero plays and show one such
row if available.

## 4. Measure daily artist activity

Use `music.tracks_played` and `music.artist`. For each UTC calendar date
and artist with at least one play, return the following fields.

| Fields | Meaning |
| --- | --- |
| `play_date`, `artist_id`, `artist_name` | Keep different artists separate even if they share a name. |
| `play_count`, `listener_count` | Count all play events and distinct listeners for that artist on that date. |
| `plays_per_listener` | Divide recorded plays by that listener count. |
| `first_play`, `last_play` | Give the earliest and latest play timestamps for the group. |

Use `DATE(played_on, 'UTC')` for the date and sort by `play_date`, then
`artist_id`. Verify the ratio for one output row. Explain who is included
in its denominator and why that matters to someone interpreting the report.

## 5. Repair a movie report by year

For each known release year, count all movies, count rated movies and
average all available ratings. Keep years with at least 20 rated movies
and an unrounded mean of at least 7.0. Review this proposal.

```sql
SELECT year, COUNT(*) AS total_movies, COUNT(rating) AS rated_movies,
       AVG(rating) AS average_rating
FROM `nyu-datasets.imdb.movies`
WHERE year IS NOT NULL AND rating >= 7.0
GROUP BY year
HAVING COUNT(rating) >= 20
ORDER BY year;
```

Correct the query and explain how a filter on individual ratings differs
from a filter on a year's average. Pick one actual year. Compare the
original and corrected summaries **before** applying the final `HAVING`
filters. Include both comparison queries and all three measures for each.
Explain the difference or why this example happens to agree.

## 6. Audit an engagement claim

An assistant claims that the political-view group with the most music likes
is the most engaged. It offers this query.

```sql
SELECT p.PoliticalViews, COUNT(*) AS music_entries, COUNT(p.ProfileID) AS profile_count
FROM `nyu-datasets.facebook.Profiles` AS p
JOIN `nyu-datasets.facebook.FavoriteMusic` AS f
    ON p.ProfileID = f.ProfileID
GROUP BY p.PoliticalViews
ORDER BY music_entries DESC;
```

Compare recorded favorite-music entries **per profile**. Include every
`PoliticalViews` group in `Profiles`, keeping missing values as their own
group. Include profiles without music entries. Count each `FavoriteMusic`
row once, even if two rows contain the same text.

Return `PoliticalViews`, `profile_count`, `music_entries` and
`entries_per_profile`. Sort by the unrounded ratio descending, then
`PoliticalViews` ascending. Explain your denominator and your changes to
the proposed query.

Verify one group with separate queries for profile count and matching music
entries. Use `IS NULL` consistently if you select the missing-value group.
Compare both counts to the report. Identify the highest ratio and all ties
before rounding. In two sentences, say what this comparison shows and what
it cannot establish about engagement.

[Previous · Joins](03-joins.md) · [Next · Subqueries](05-subqueries.md)
