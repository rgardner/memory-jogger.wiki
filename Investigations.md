# Introduction

This page contains my research into various functionality, bugs, and other tools.

## PostgreSQL Full Text Search

PostgreSQL supports full text search, meaning you can run a search query against rows in the database and get back an ordered list of ranked results. It has [comprehensive documentation](https://www.postgresql.org/docs/12/textsearch.html). PostgreSQL refers to "documents" and "queries", where "documents" are the concatenation of 1+ columns from 1+ tables and queries are a sequence of words with optional special characters. For Memory Jogger to use it, we would probably have a set up like this:

* A "document" would be a Saved Item title, excerpt, body, and URL
   * If needed, we can [weight](https://www.postgresql.org/docs/12/textsearch-controls.html#TEXTSEARCH-RANKING) some of these columns more than others (e.g. title and URL over body)
* [Create an index](https://www.postgresql.org/docs/12/textsearch-tables.html#TEXTSEARCH-TABLES-INDEX) to speed up repeated queries

**Note:** Memory Jogger is using [PostgreSQL 12.2](https://www.postgresql.org/docs/12/) as of [March 21, 2020](https://data.heroku.com/datastores/652d1af7-5686-4136-bfcd-c1262b41e753).