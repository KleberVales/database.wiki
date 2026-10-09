# postgresql-tutorial

## 1. What is PostgreSQL?

## 2. Databases 

## 3. Schemas

## 4. Tables 

## 5. Data Types

## 6. Constraints

## 7. Relationships

## 8. Queries (DML)

## 9. Filtering & Ordering

## 10. Joins 

## 11. Aggregations 

## 12. Indexes 

## 13. Transactions

## 14. Security & Roles

## 15. Views & Functions

## 16. Backup & Restore

## 17. Access PostgreSQL

---
|||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\///////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////////|||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||
---

# postgresql-tutorial

## 1. What is PostgreSQL?

PostgreSQL is Relational Database Management Systems (RDBMS), Open source and free.

## 2. Databases 

Database: Logical container for data. It can contain structured data (tables with rows and columns), semi-structured data (JSON, XML), or unstructured data (free text, images, videos). It is accessed and manipulated through a DBMS (Database Management System), such as MySQL, PostgreSQL, or SQL Server.

## 3. Schemas

Schema: Namespace to organize database objects(tables, sequences, indexes, views, functions, operators).\
Namespace Role: Objects in different schemas can share the same name without conflict (e.g., sales.orders and hr.orders).\
Default Schema: Every PostgreSQL database has a built-in schema called public, where objects are created if no schema is specified.\
Access Control: Schemas support privileges, meaning you can restrict or allow users to access specific schemas.\
Analogy: Schemas are like directories in an operating system, but they cannot be nested. 

## 4. Tables 

A table is a collection of related data organized into rows and columns within a database.

- Rows (tuples): Each row is a single record (e.g., one customer, one order).
- Columns (attributes): Each column defines a data field (e.g., customer name, order date).
- Data types: Each column has a specific type (integer, text, date, etc.), which determines what kind of values can be stored.

## 5. Data Types

- Numeric: INTEGER, BIGINT, SERIAL, NUMERIC, FLOAT
- Character: VARCHAR(n), CHAR(n), TEXT
- Date/Time: DATE, TIME, TIMESTAMP, INTERVAL
- Boolean: BOOLEAN
- UUID
- JSON / JSONB
- ARRAY

## 6. Constraints

- PRIMARY KEY
- FOREIGN KEY
- UNIQUE
- NOT NULL
- CHECK
- DEFAULT

## 7. Relationships

- One-to-One
- One-to-Many
- Many-to-Many (junction table)

## 8. Queries (DML)

Basic Commands

```sql
SELECT * FROM users;
INSERT INTO users (name, email) VALUES ('Kleber', 'k@email.com');
UPDATE users SET name = 'New Name' WHERE id = 1;
DELETE FROM users WHERE id = 1;
```

## 9. Filtering & Ordering

- WHERE, AND, OR
- ORDER BY
- LIMIT, OFFSET
- LIKE, ILIKE
- IN, BETWEEN

## 10. Joins 

- INNER JOIN
- LEFT JOIN
- RIGHT JOIN
- FULL JOIN

## 11. Aggregations 

- COUNT, SUM, AVG, MIN, MAX
- GROUP BY
- HAVING

## 12. Indexes 

Improve query performance:

```sql
CREATE INDEX idx_users_email ON users(email);
```

- Types:

   - B-tree (default)
   - Hash
   - GIN / GiST (JSON, full-text search)

## 13. Transactions

- ACID compliant

```sql
BEGIN;
UPDATE accounts SET balance = balance - 100 WHERE id = 1;
UPDATE accounts SET balance = balance + 100 WHERE id = 2;
COMMIT;
```

- ROLLBACK to cancel

## 14. Security & Roles

- Roles = users + permissions

```sql
CREATE ROLE app_user LOGIN PASSWORD '123';
GRANT SELECT, INSERT ON users TO app_user;
```

## 15. Views & Functions

- View: Stored query

```sql
CREATE VIEW active_users AS
SELECT * FROM users WHERE active = true;
```

- Functions (PL/pgSQL)

```sql

CREATE FUNCTION get_user_count()
RETURNS INTEGER AS $$
BEGIN
  RETURN (SELECT COUNT(*) FROM users);
END;
$$ LANGUAGE plpgsql;

```

## 16. Backup & Restore

- Backup: pg_dump
- Restore: pg_restore
- Full cluster: pg_dumpall


## 17. Access PostgreSQL

access a PostgreSQL database running inside a Docker container

```bash
docker exec -it <container_name_or_id> psql -U <postgres_username> -d <database_name>
```




