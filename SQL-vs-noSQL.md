## SQL
Relational Database Systems (RDBS) implement the relational model, which provides structure for the data being dealt with. The model shapes whatever information to be stored by defining them as related entities with attributes across tables (i.e. schemas). With tables, each column (e.g. attribute) holds a different type (e.g. data type) of information. RDBS work with and through setting constraints to validate writes and updates to the database.

Each record in the database, uniquely identified with keys, translates to a row that belongs to a table, with each row's series of attributes being represented as the columns of a table -- all related together, as defined within the relational model.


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

(+) Extensible (e.g. user defined functions/data types,  stored procedures, etc.), objective (see example), inheritance
(-) Performance for read-heavy ops
Use cases: need for data reliability/integrity, complex/custom procedures, integration, complex designs
Avoid when: need speed, need simple set up, replication (master/slave database)

#### Objective example
`SELECT `
  `author.id, `
  `author.name,`
  `array_agg(post) AS posts`
`FROM `
  `author `
    `LEFT JOIN post ON `
        `author.id = post.author_id `
`GROUP BY `
  `author.id;`

| id |   name   |                  posts                 |
+----+----------+----------------------------------------+
|  1 | John Doe | {"(1,'first post')","(2,'new post')"}  |
+----+----------+----------------------------------------+
|  2 | Edgar    | {"(3,'Hello world')"}                  |
+----+----------+----------------------------------------+

| id |   name   |                  posts                 |
+----+----------+----------------------------------------+
|  1 | John Doe | {"(1,'first post')","(2,'new post')"}  |
+----+----------+----------------------------------------+
|  2 | Edgar    | {"(3,'Hello world')"}                  |
+----+----------+----------------------------------------+


## NoSQL
lorem ipsum

## Sources
[Digital ocean - sqlite vs mysql vs postgresql](https://www.digitalocean.com/community/tutorials/sqlite-vs-mysql-vs-postgresql-a-comparison-of-relational-database-management-systems), 
[Github - Objects in PostgreSQL](https://stackoverflow.com/questions/4700036/objects-in-postgresql),