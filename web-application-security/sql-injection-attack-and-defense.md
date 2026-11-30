# SQL injection: attack and defense

## Goal
Exploit SQL injection in both SELECT and UPDATE statements, then fix the code.

## Environment
A containerized training lab with a sample employee management web application.

## What I did
1. **Database basics.** Logged in to the database and listed the tables.
2. **SELECT injection.** Logged in as an administrator without knowing any credentials, first through the web form and then from the terminal with `curl`, URL encoding special characters (`%27` for a quote, `%20` for a space) and wrapping the URL in single quotes.
3. **UPDATE injection.** The edit profile page built an UPDATE query from user input. Because UPDATE can change data, the impact is higher than a read-only SELECT. I used it to change another user's stored password hash and to alter a salary value.
4. **Countermeasure.** Rewrote the vulnerable code with **prepared statements**, which compile the query with placeholders before any user input is added, so input can never change the query structure.

## Key takeaways
* SELECT injection leaks data. UPDATE injection can change or destroy it.
* Prepared statements fix the root cause. Escaping and blacklists only reduce it.
* Passwords stored as fast, unsalted hashes are easy to replace or crack once the database is reachable.

## How this applies in the real world
Code reviewers and testers look for string-built queries and recommend parameterized queries. Understanding UPDATE injection shows why integrity, not only confidentiality, is at risk.

## Screenshots
![Login bypass with curl](images/sqli-01-curl-bypass.png)
![Prepared statement fix](images/sqli-02-prepared-statement.png)
