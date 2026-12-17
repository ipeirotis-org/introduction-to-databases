# Assignment 3 · Joins

[Fall 2026](README.md) · [Module 3](../../module3/) · [Join videos](../../videos.md#4-join-tables)

An album ID can recur under a different artist. How can you tell whether
each track is attached to the right album?

Use [Music](https://console.cloud.google.com/bigquery?p=nyu-datasets&d=music&page=dataset)
and its [schema](../../schemas/music.md). Write each query in GoogleSQL
with table aliases and explicit `JOIN ... ON` conditions. Save your SQL
and the requested evidence.

## 1. Build a track catalog

Join `track`, `album` and `artist`. Return `artist_id`, `album_id`,
`track_id`, `artist_name`, `album_name` and `track_name` for every track.
Sort by the three ID columns in that order.

## 2. Fix a plausible join

Run this query for review. It associates some tracks with the wrong album.

```sql
SELECT t.artist_id AS track_artist_id, t.album_id, t.track_id, t.track_name,
       a.artist_id AS album_artist_id, a.album_name
FROM `nyu-datasets.music.track` AS t
INNER JOIN `nyu-datasets.music.album` AS a
    ON t.album_id = a.album_id
ORDER BY t.artist_id, t.album_id, t.track_id, a.artist_id;
```

Copy one incorrect result row. Write a corrected query and explain the
original error in one sentence.

## 3. Show who played each track

Use `INNER JOIN` to connect `tracks_played`, `users` and `track`. Return
`user_id`, `first_name`, `last_name`, `track_name` and `played_on`. Preserve
each play as a separate row. Sort by `user_id`, then `played_on`.

## 4. Find New Order listeners

Use `users`, `tracks_played` and `artist` to find everyone who has played at
least one track by New Order. Return each listener's `user_id`,
`first_name` and `last_name` once. Sort by `user_id`.

## 5. Keep every user

Show each user and the times they played New Order (`artist_id = 1`).
Keep users with no such plays and show `NULL` for their `played_on`.
Return `user_id`, `first_name`, `last_name` and `played_on`. Sort by
`user_id`, then `played_on`.

Start with `users` and use a `LEFT JOIN` to `tracks_played`. Put the artist
condition alongside the user match in `ON`. In one sentence, explain what
would happen if you moved that condition to `WHERE`.

## 6. Find users with no plays

Use a `LEFT JOIN` and an `IS NULL` test on `users` and `tracks_played` to
find users who have never played any track. Return `user_id`, `first_name`
and `last_name`, sorted by `user_id`.

[Previous · Filter and verify](02b-verification.md) · [Next · Aggregation](04-aggregation.md)
