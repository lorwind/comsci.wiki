### DDL Commands
Data Definition Language has an implicit COMMIT that makes every changes permanent in DB

DDL - No Commit and Rollback 
ALTER TABLE
ALTER VIEW
CREATE DATABASE database_name;
CREATE TABLE ta
CREATE VIEW
DROP DATABASE
DROP TABLE
DROP VIEW
TRUNCATE TABLE

CREATE DATABASE database_name;
```sql
CREATE DATABASE LorwinDB;
```

DROP DATABASE database_name;
```sql
DROP DATABASE LorwinDB;
```

CREATE TABLE table_name;
```sql
CREATE TABLE LorwinTable
(
ID      INT         NOT NULL,
NAME    VARCHAR(20) NOT NULL,
AGE     INT         NOT NULL,
ADDRESS VARCHAR(50),
PRIMARY KEY(ID)
);
```

### DML Commands
Data Manupulation Language requires commit if there is a need make any changes permanent.

MySQL defaults to `SET autocommit = 1;`


```sql
INSERT INTO
UPDATE
DELETE FROM
```