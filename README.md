# Databases for Business Analytics

**Panos Ipeirotis · NYU Stern**

Learn to design relational databases and use SQL to answer business questions. How many cars are for sale? Can a customer have zero orders and still appear in a sales report? What happens to the average movie rating when some ratings are missing?

## Watch the lectures

[**Watch the full YouTube playlist**](https://www.youtube.com/playlist?list=PLqAPn_b_yx0QcOgEvAKQQ5yzplFI-FOQI) · [Video guide by topic and duration](videos.md)

The first four modules have **42 instructional videos** totaling about **5½ hours**. Start with the [course introduction](https://www.youtube.com/watch?v=dw3jFpkbAdM), or jump to [relationships and cardinalities](https://www.youtube.com/watch?v=ecDKgZ9giWs), [missing values](https://www.youtube.com/watch?v=6OHuAEF440Q), [outer joins](https://www.youtube.com/watch?v=YxsXj47MW_E) or [grouping by year](https://www.youtube.com/watch?v=6jmu1IAvKz8).

## Work with the data

- **[Try three queries in BigQuery](bigquery/)** using the public [`nyu-datasets` project](https://console.cloud.google.com/bigquery?p=nyu-datasets&page=project). Start with a shortlist of movies, then see what changes when you add genres.
- **[Work through the Fall 2026 assignments](offerings/2026-fall/)** from NYU Brightspace. Design a vehicle marketplace, analyze music plays and verify SQL proposed by an AI assistant.
- **[Browse practice questions by topic](question-bank/by-topic.md)** or [open the database diagrams](schemas/).

## Modules

### [Module 1: Entity-Relationship Model and Relational Databases](module1/)

- Entities, Primary Keys, and Attributes
- Relations and Cardinality (One-to-One, One-to-Many, Many-to-Many)
- From ER Diagram to Relational Schema
- SQL Statements for Creating Tables

### [Module 2: Selection & Filtering Queries](module2/)

- Navigating a Database
- Selection queries: `SELECT`, `AS`, `DISTINCT`, `ORDER BY`, `LIMIT`
- Filtering with `WHERE`: Boolean operators, `IN`, `LIKE`, `BETWEEN`
- Handling `NULL` values
- Conditional logic with `CASE WHEN`
- Attribute-level functions: string, date, and NULL functions

### [Module 3: JOIN Queries](module3/)

- Inner Joins
- Self Joins
- Outer Joins (LEFT, RIGHT, FULL)
- Semi-joins and Anti-joins

### [Module 4: Aggregate Queries](module4/)

- Aggregation functions: `COUNT`, `SUM`, `AVG`, `MAX`, `MIN`, `STDEV`
- `GROUP BY` on single and multiple attributes
- Filtering groups with `HAVING`
- Combining JOINs and GROUP BY

### [Module 5: Subqueries](module5/)

- Subqueries with single-value results
- Semi-joins and Anti-joins using `IN`
- Derived tables
- `WITH` clause (Common Table Expressions)
- Comparison: CTEs vs. temporary tables vs. views

### [Module 6: Window Functions](module6/)

- Window definition: `OVER(ORDER BY)`
- Ranking functions: `RANK`, `DENSE_RANK`, `ROW_NUMBER`
- Partitioned windows: `OVER(PARTITION BY ... ORDER BY ...)`
- Offset functions: `LEAD`, `LAG`, `FIRST_VALUE`, `LAST_VALUE`
- Frame definitions and rolling aggregations

---

## Additional Resources

### Practice Platforms

- [StrataScratch](https://platform.stratascratch.com/coding) — SQL interview questions from tech companies
- [LeetCode Database Problems](https://leetcode.com/problemset/database/)
- [DataLemur](https://datalemur.com/) — SQL interview prep
- [W3Resource SQL Exercises](https://www.w3resource.com/sql-exercises/)

### Tutorials

- [Mode SQL Tutorial](https://mode.com/sql-tutorial/) — Basics to advanced
- [Khan Academy: Introduction to SQL](https://www.khanacademy.org/computing/computer-programming/sql) — Video-based intro
- [W3Schools SQL](http://www.w3schools.com/sql/) — Hands-on examples
- [Codecademy: Learn SQL](https://www.codecademy.com/learn/learn-sql)
- [How to Teach People SQL](https://dataschool.com/how-to-teach-people-sql/) — Great visualizations

### Books & Guides

- [Learning MySQL](http://shop.oreilly.com/product/9780596008642.do) — Comprehensive textbook
- [Become a SELECT Star!](https://gumroad.com/l/sql-zine) by Julia Evans — Visual SQL zine
- [SQL Data Manipulation for Data Scientists](https://www.stratascratch.com/guides/) — Advanced techniques
- [SQL Best Practices](https://data36.com/sql-best-practices-data-analysts/) — Writing readable SQL

---

## Setup

All notebooks use Google BigQuery. To run them:

1. Open a course notebook in Google Colab
2. Authenticate with your Google account
3. Replace `'your-project-id'` with your Google Cloud project ID

The queries use publicly accessible datasets in the `nyu-datasets` project.
