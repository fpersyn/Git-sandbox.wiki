## SQL

### SQLite

(+) File based = no need for a server, standards-aware
(-) no user management, lacks performance tinkering
Use cases: embedded applications (single-user apps, mobile apps or games), disk access replacement, development and testing
Avoid when: multi-user apps, high write volumes

### MySQL

(+) Easy, feature-rich, secure, scalable, speedy
(-) Limitations, reliability issues, stagnated vendor development
Use cases: distributed operations, high security, 
Avoid when: need to be fully SQL compliant, need advanced features (e.g. full-text search)

### PostgreSQL

(+) Extensible (e.g. stored procedures and user defined functions), objective
(-) Performance for read-heavy ops
Use cases: need for data reliability/integrity, complex/custom procedures, integration, complex designs
Avoid when: need speed, need simple set up, replication (master/slave database)


## NoSQL
lorem ipsum

## Footnotes
Notes based on [digital ocean community post](https://www.digitalocean.com/community/tutorials/sqlite-vs-mysql-vs-postgresql-a-comparison-of-relational-database-management-systems).