# Assignment 2b · SQL retrieval, filtering and verification

[Fall 2026](README.md) · [Module 2](../../module2/) · [Filtering videos](../../videos.md#3-filter-rows-and-handle-missing-data)

Your colleague wants a list of inexpensive cars that are currently available.
Before trusting a query, decide which records count as available and what
price you should compare. You will return to this request in question 12.

## Data and approach

| Dataset | Tables |
| --- | --- |
| [Music](https://console.cloud.google.com/bigquery?p=nyu-datasets&d=music&page=dataset) | `artist`, `album`, `track` |
| [CarConnect](https://console.cloud.google.com/bigquery?p=nyu-datasets&d=carconnect_teaching&page=dataset) | `vehicles`, `listings`, `sale_transactions` |

CarConnect is a fictional snapshot from September 14, 2026. Prices are in
US dollars. Use full VINs. A listing advertises a vehicle and a transaction
records a completed sale.

Use one table per query. For example, reference the listings table as
`nyu-datasets.carconnect_teaching.listings` in backticks. You can read row
counts from BigQuery's results panel. Save the SQL you ran as text with the
requested checks. Unless specified otherwise, sort in ascending order.
Use the data as stored. Keep hypothetical tests separate from the tables.

## Part A · Retrieve and organize records

### 1. Explore the vehicles

Return every column from `vehicles`. Sort by `model_year` descending, then
`vin` ascending.

### 2. Prepare a track directory

From `track`, display only `track_name` as `title` and `time` as
`playing_time`. Preserve separate records with identical displayed values.
Sort by `track_name`, `artist_id`, `album_id` and `track_id`. Explain in one
sentence whether the aliases change the stored column names.

### 3. Page through the longest tracks

Display `artist_id`, `album_id`, `track_id`, `track_name` and `time`.
Write one query for the five longest tracks and a second query for the
next five using `OFFSET`. Sort by unrounded `time` descending with missing
times last. Break ties using all three IDs in the order shown. Together
these IDs identify a track. Label the two pages.

### 4. Find the three lowest asking prices

Consider listings of **every** status. Return the three lowest asking
prices. Display `listing_id`, `vin`, `asking_price` as `advertised_price`,
and `status`. Sort by price, then listing ID.

### 5. Distinguish vehicles from sales

From `sale_transactions`, return `vin` once per sale. In a second query,
return each distinct VIN once. Sort both by VIN, record both row counts
and explain why repeated VINs need not indicate duplicate sale records.

## Part B · Translate requirements into filters

### 6. Follow an observed identifier

Find the artist named exactly **The Rolling Stones**. Return `artist_id`
and `artist_name`. Use the ID you found in a second query to list that
artist's `artist_id`, `album_id` and `album_name`, sorted by album name
and then album ID. Include the ID you used.

### 7. Search track titles

Find tracks containing `love` anywhere in the title, ignoring capitalization.
For example, *Lovebird* qualifies. Display `artist_id`, `album_id`,
`track_id` and `track_name`. Sort by title, then by the three IDs in the
order shown. Keep distinct records that share a title.

### 8. Combine status and price conditions

Find listings with status `Active` or `Withdrawn` and an asking price
strictly below $22,000. Return `listing_id`, `vin`, `asking_price` and
`status`, sorted by asking price and then listing ID. Write equivalent
queries using `OR` and `IN`. Apply the price condition to both statuses.

### 9. Retrieve sales in a date range

Return `transaction_id`, `vin`, `sale_date` and `sale_price` for completed
sales from September 1 through September 14, 2026, inclusive. Sort by
sale date and then transaction ID.

### 10. Handle missing buyer-agent references

Return `transaction_id` and `buyer_agent_id`, sorted by transaction ID,
for each of these requests.

- Sales with a recorded buyer-agent ID different from 1.
- Those sales plus sales with no buyer-side agent recorded.

List the transaction IDs from each query. Explain why the first condition
alone excludes missing references. Be precise about what the absence of
a recorded ID can tell you.

## Part C · Evaluate AI-generated SQL

### 11. Audit a plausible answer

Find albums whose titles begin with a letter from F through R inclusive,
ignoring capitalization. Use the first character as stored, including the
initial T in “The.” An assistant proposes this query for review.

```sql
SELECT artist_id, album_id, album_name
FROM `nyu-datasets.music.album`
WHERE album_name > 'E' AND album_name < 'S'
ORDER BY album_name, artist_id, album_id;
```

1. Explain why the query can run successfully yet fail the request. Identify the problem in the comparisons.
2. For each of *Echoes*, *Foxtrot*, *Revolver*, *Sticky Fingers* and *foxtrot*, record whether the request includes it and whether the query includes it.
3. Run the proposed query and a corrected version with the same output and sort order. You may use `UPPER` and `SUBSTR`.
4. Find one actual album that exposes the difference. Report its artist ID, album ID, title and inclusion in each result.

Keep the explanation to about 150 words, excluding SQL and title checks.

### 12. Decide whether to accept an assistant's work

Return to the request for inexpensive cars. The team agrees that a car
qualifies if the listing is `Active` and the asking price is **strictly
below $15,000** in the snapshot. Return one row per qualifying listing,
with `listing_id`, `vin`, `asking_price` and `status`, sorted by asking
price and then listing ID.

Work with an AI assistant. Give it the table schema or have it inspect the
schema. Run its proposed SQL yourself or have the assistant run it, inspect
the result and revise if necessary. Report the following.

- **Interpretation.** Identify two choices hidden in the original request. Explain how the agreed definition resolves them and why the price comes from a listing.
- **Tool and execution.** Name the assistant and state who ran the query.
- **Final SQL and result.** Include the query you ran and the complete result as a small text table.
- **Checks.** Find one qualifying listing, one below $15,000 with the wrong status, and one active listing that fails the price test. For each, show ID, price, status, expected inclusion and actual inclusion. Separately consider a hypothetical active listing priced at exactly $15,000.
- **Decision.** Explain in one or two sentences why you accepted or changed the first query. An accurate first attempt is fine. Your checks should support your decision.

Use about 200 words of prose, apart from the SQL, result and checks.

[Previous · Selection](02a-selection.md) · [Next · Joins](03-joins.md)
