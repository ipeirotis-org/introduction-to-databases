# Databases for Business Analytics · Video lectures

[Watch the full YouTube playlist](https://www.youtube.com/playlist?list=PLqAPn_b_yx0QcOgEvAKQQ5yzplFI-FOQI) · 5h 29m · Panos Ipeirotis, NYU Stern

The recordings cover the first four [course modules](README.md). Pick a question to start, or follow the sequence below. Each section ends with an exercise.

| Your question | Start here |
| --- | --- |
| How many plans can one customer have? | [Relationships and Cardinalities](https://www.youtube.com/watch?v=ecDKgZ9giWs) · 8:21 |
| Why did my filter drop rows with missing values? | [NULL Value](https://www.youtube.com/watch?v=6OHuAEF440Q) · 5:53 |
| How do I find the top dramas from 2000? | [Step-by-step join](https://www.youtube.com/watch?v=44h-u_x7u5o) · 7:45 |
| How do I keep restaurants with no reviews? | [Outer Joins Introduction](https://www.youtube.com/watch?v=YxsXj47MW_E) · 4:33 |
| How do I return one row per year? | [Movie Statistics by Year](https://www.youtube.com/watch?v=6jmu1IAvKz8) · 10:18 |

## 1. Read a database diagram

| Video | Time |
| --- | ---: |
| [Introduction to the Course](https://www.youtube.com/watch?v=dw3jFpkbAdM) | 1:54 |
| [Entity-Relationship Model, Entities, Attributes, and Primary Keys](https://www.youtube.com/watch?v=m2i4KVXrrEQ) | 8:43 |
| [Relationships and Cardinalities](https://www.youtube.com/watch?v=ecDKgZ9giWs) | 8:21 |
| [Entity Relationship Diagrams](https://www.youtube.com/watch?v=MXd1yzEwVYg) | 11:05 |

**Try it.** On the [cellular operator diagram](module1/practice_questions.md), trace the relationship between a plan and a handset. Which end tells you whether a handset can appear on multiple plans?

## 2. Explore a table and choose columns

| Video | Time |
| --- | ---: |
| [Intro to SQL](https://www.youtube.com/watch?v=XqGKb235IVs) | 2:22 |
| [Navigating a Database](https://www.youtube.com/watch?v=pyBN57RvmBE) | 5:23 |
| [Select \* Statement](https://www.youtube.com/watch?v=rgWZ51xb3mw) | 6:07 |
| [Select \* Statement EXTRA](https://www.youtube.com/watch?v=QMfCxGnTTws) | 3:14 |
| [Select Attributes & Select Attributes As](https://www.youtube.com/watch?v=9vvcCcMcJS4) | 10:43 |
| [Select Distinct](https://www.youtube.com/watch?v=Q38lmyjZPK8) | 7:43 |
| [Order By / Limit](https://www.youtube.com/watch?v=UkY1YFi_MT4) | 8:01 |

**Try it.** Open the [selection notebook](module2/B-Selection_Queries.ipynb). Predict what happens to the number of distinct rows when you add a second column to the query. Then test it.

## 3. Filter rows and handle missing data

| Video | Time |
| --- | ---: |
| [WHERE Simple Equality Conditions](https://www.youtube.com/watch?v=gcym62xq8FI) | 9:43 |
| [WHERE Boolean Operators](https://www.youtube.com/watch?v=_IhZWskHbhE) | 11:23 |
| [WHERE Inequality Operators](https://www.youtube.com/watch?v=IOwmyujzvgo) | 9:49 |
| [IN Operator](https://www.youtube.com/watch?v=1qYZxh87Ug4) | 7:11 |
| [Approximate Queries using LIKE](https://www.youtube.com/watch?v=20DEOiSwJ9o) | 11:34 |
| [NULL Value](https://www.youtube.com/watch?v=6OHuAEF440Q) | 5:53 |
| [Floating Point Numbers (Optional)](https://www.youtube.com/watch?v=gqIVxmc7aNY) | 5:53 |
| [Activity: Dealing with Dirty Data](https://www.youtube.com/watch?v=xalQLiqVT6w) | 16:43 |

**Try it.** In the [filtering exercises](module2/practice_questions_filtering.md), find the freelance reviewers. Would your query still work if an unknown affiliation were stored as an empty string?

## 4. Join tables

| Video | Time |
| --- | ---: |
| [Joins: What are they?](https://www.youtube.com/watch?v=bf0jqYTg2v0) | 4:45 |
| [Introduction to Inner Joins](https://www.youtube.com/watch?v=S9WHppyJsek) | 4:44 |
| [Inner Joins Examples](https://www.youtube.com/watch?v=oonbm3p-YGw) | 7:16 |
| [Inner Joins Example Part 2](https://www.youtube.com/watch?v=RQUSMes6bjY) | 8:54 |
| [JOINS Step by Step: Top Dramas in the Year 2000](https://www.youtube.com/watch?v=44h-u_x7u5o) | 7:45 |
| [JOINS Step by Step: James Bond Movies](https://www.youtube.com/watch?v=zOwfDSznLsk) | 9:26 |
| [JOINS Step by Step: Brad Pitt Movies](https://www.youtube.com/watch?v=w3nOROdb09s) | 5:34 |
| [Example JOIN: Facebook](https://www.youtube.com/watch?v=ThOnlXcMTAc) | 11:37 |
| [Self Joins](https://www.youtube.com/watch?v=TfSv_VbLikc) | 8:49 |
| [Outer Joins Introduction](https://www.youtube.com/watch?v=YxsXj47MW_E) | 4:33 |
| [Outer Joins Example](https://www.youtube.com/watch?v=ZxY4_szHaF8) | 12:04 |

**Try it.** Start with the [restaurant reviews exercise](module3/practice_questions_joins_restaurants.md). Write one query that lists only restaurants with comments and another that keeps every restaurant. Predict the output for a restaurant with three reviews and one with none.

## 5. Count, group and compare

| Video | Time |
| --- | ---: |
| [Introduction to Aggregation Functions](https://www.youtube.com/watch?v=laOjeBGHbVw) | 4:20 |
| [Common Aggregation Functions](https://www.youtube.com/watch?v=SXu_kMMUYSM) | 10:32 |
| [Introduction to GROUP BY](https://www.youtube.com/watch?v=3HfICr3G2gc) | 10:21 |
| [Example GROUP BY: Movie Statistics by Year](https://www.youtube.com/watch?v=6jmu1IAvKz8) | 10:18 |
| [GROUP BY Examples: Additional Examples on IMDB](https://www.youtube.com/watch?v=KZXcAOIDPzo) | 10:38 |
| [Aggregates with Multiple Attributes in GROUP BY](https://www.youtube.com/watch?v=HA_AAr0pNxY) | 7:07 |
| [Introduction to HAVING Clause](https://www.youtube.com/watch?v=Zg4nR8QPeaY) | 3:21 |
| [HAVING Examples](https://www.youtube.com/watch?v=K7SBAurJXyo) | 5:25 |
| [Integrated Queries: Statistics on Movie Genres](https://www.youtube.com/watch?v=Pbifh2BHPFM) | 9:08 |
| [Integrated Queries: Statistics on Directors](https://www.youtube.com/watch?v=aeXWO4xHsTw) | 9:54 |
| [Integrated Queries: Role Analysis](https://www.youtube.com/watch?v=T0w4uhj5-2c) | 8:43 |
| [Conclusion](https://www.youtube.com/watch?v=eUrmYZpRYA0) | 1:39 |
| [Databases Credits](https://www.youtube.com/watch?v=6RCeQ_M4IYU) | 0:07 |

**Try it.** In the [join and aggregation exercises](module4/practice_queries_join_and_aggregation.md), count the reviews for each restaurant. After a left join, compare `COUNT(*)` with a count of the restaurant key from the reviews table. Which count should you report for a restaurant that has no reviews?

Continue with [subqueries](module5/) and [window functions](module6/).
