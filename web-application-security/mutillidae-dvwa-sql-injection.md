# Error-based SQL injection on a training app

## Goal
Use error-based SQL injection against an intentionally vulnerable web application to enumerate a database step by step.

## Environment
Two training web applications (Mutillidae and DVWA) on a local virtual lab.

## What I did
1. Triggered a database error on a user info page to confirm the input was injectable and to learn how the query was built.
2. Extracted the current database user, database name and server version.
3. Listed the tables in the database.
4. Listed the columns of the users table.
5. Dumped the rows of the users table.

## Key takeaways
* Verbose database errors give an attacker a map of the query. Production systems should show generic errors and log details privately.
* The same five steps (confirm, fingerprint, tables, columns, data) apply to most SQL injection cases.

## How this applies in the real world
Penetration testers follow this same enumeration sequence on authorized engagements. Defenders use it to see why verbose errors and over-privileged database accounts are reported as findings.

## Screenshots
![Error message from injected input](images/mutillidae-01-error.png)
![Table listing](images/mutillidae-02-tables.png)
