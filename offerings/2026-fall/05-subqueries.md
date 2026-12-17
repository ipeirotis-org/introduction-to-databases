# Assignment 5 · Subqueries

[Fall 2026](README.md) · [Module 5](../../module5/) · [BigQuery guide](../../bigquery/)

Who counts toward an average? Can a missing ID change which users appear in a report? In each exercise, explain what the inner query returns and how you checked the result.

Use GoogleSQL in BigQuery. The [IMDb schema](../../schemas/imdb-schema.md) and [Music schema](../../schemas/music.md) show the columns and keys. Include your setup SQL when you use temporary tables. Run statements that share a temporary table together as one script.

## 1. Movies above the overall average

Use a scalar subquery to list movies in `nyu-datasets.imdb.movies` whose rating is strictly above the average of all known movie ratings. Return `id`, `name`, `year`, and `rating`. Sort by rating descending, then ID ascending.

- Calculate the average separately. Report it and the number of rated movies behind it. Use one returned movie to check the comparison. If the result is empty, explain what that implies.
- Why does the subquery return one value? How do missing ratings affect the average and the final filter?
- An AI assistant replaces the subquery with `SELECT rating FROM ...`. What could go wrong? Would adding `LIMIT 1` answer the original question?

## 2. Membership without duplicate users

Find registered users who have played at least one New Order track (`artist_id = 1`). Use `IN` with a subquery. Return one row per user with `user_id`, `first_name`, and `last_name`, sorted by `user_id`. Leave `DISTINCT` out of the outer query.

An assistant proposes this alternative.

```sql
SELECT u.user_id, u.first_name, u.last_name
FROM `nyu-datasets.music.users` AS u
JOIN `nyu-datasets.music.tracks_played` AS p
    ON u.user_id = p.user_id
WHERE p.artist_id = 1
ORDER BY u.user_id;
```

Explain why this join may repeat users while your `IN` query returns each user once. Write a separate check for a registered user with more than one New Order play. Report that user's play count and the number of rows each query produces for that user. If you find no such user, say so and explain why matching outputs here would leave the general question open.

## 3. A NULL that changes the answer

Use only the temporary tables below. You want registered users with no matching play. A play with an unknown user ID cannot establish a match to a registered user.

**Predict the output of the final query before you run it.** Keep your prediction even if the result surprises you.

```sql
CREATE TEMP TABLE fixture_users AS
SELECT 1 AS user_id
UNION ALL
SELECT 2
UNION ALL
SELECT 3;

CREATE TEMP TABLE fixture_plays AS
SELECT 1 AS user_id
UNION ALL
SELECT CAST(NULL AS INT64);

SELECT u.user_id
FROM fixture_users AS u
WHERE u.user_id NOT IN (
    SELECT p.user_id
    FROM fixture_plays AS p
)
ORDER BY u.user_id;
```

1. Record the actual output. Repair the query while retaining `NOT IN`. Show the corrected result with one `user_id` per qualifying user, sorted ascending.
2. Explain the original comparison for user 1 and for users 2 and 3. Distinguish `FALSE` from `UNKNOWN` (`NULL`). Which truth values pass a `WHERE` filter?
3. Remove the row with the missing ID from the definition of `fixture_plays`. Run both queries in a fresh script and report whether they agree.

## 4. Above average among which users?

Find registered users whose play count is strictly above the average across **all registered users**, including those with zero plays. Each replay counts as another event.

Build a derived table or temporary table with one row per registered user and their `play_count`. Use a scalar subquery over that result to calculate the average. Return `user_id`, `play_count`, and `average_play_count`, sorted by play count descending and user ID ascending. Compare against the unrounded average. You may display it to two decimal places.

An assistant suggests the following benchmark. Assuming every play refers to a registered user with a nonmissing ID, which population does it measure? Why might it differ from the requested benchmark?

```sql
SELECT COUNT(*) / COUNT(DISTINCT user_id) AS average_play_count
FROM `nyu-datasets.music.tracks_played`;
```

Check your intermediate table.

- Report its row count, number of users with zero plays, and total plays. Compare the row count with an independent count of `nyu-datasets.music.users`.
- Verify the all-user mean by dividing total plays by the intermediate row count.
- Calculate the mean among rows with `play_count > 0` and compare the two averages. If everyone has plays, explain the agreement. If nobody has plays, report the active-user mean as undefined (`NULL`).

## 5. Eligible names

Use `nyu-datasets.imdb.actors`. Exclude missing first names and names containing a period or either parenthesis. Otherwise keep spelling and capitalization exactly as stored.

1. Create a temporary table called `eligible_names` with one row per `first_name` appearing in at least 50 records. Include `total_records`. Every recorded gender value, including a missing value, counts toward eligibility.
2. Use `IN` with a subquery over `eligible_names` to build `name_frequencies`. For each eligible name, return `first_name`, `total_records`, `male_records` (M), `female_records` (F), and `other_or_missing_records` (everything else). Sort by total records descending, then first name ascending.
3. An assistant applies the threshold separately within each gender before combining the results. Explain how that changes eligibility for a name with 35 M records and 20 F records.
4. Write a check that returns any row where the three component counts fail to sum to the total or the total falls below 50. Report the number of violations and any rows returned. Explain what this check tests and one thing it cannot establish.

## 6. Audit a claim about names

Reuse `name_frequencies`. Keep names with both `male_records > 0` and `female_records > 0`. Return `first_name`, `male_records`, `female_records`, `ratio`, and `balance_score`.

| Measure | Definition |
| --- | --- |
| `ratio` | `male_records / female_records` |
| `balance_score` | `ABS(LOG10(ratio))` |

Use a derived table or temporary table to calculate the ratio before computing the score. Display both measures to four decimal places. Sort all qualifying names by **unrounded** score ascending, then first name ascending.

Test the formula on the hypothetical count pairs (50, 50), (90, 10), and (10, 90). Report the three scores and explain why reversing the counts should leave the score unchanged.

An assistant claims, “The names at the top are the best names for predicting anyone’s gender.” In two or three sentences, explain what the ranking measures, which records the ratio omits, and why these historical actor records cannot support that claim about individuals or a different population.

---

[Previous · Aggregation](04-aggregation.md) · [All assignments](README.md)
