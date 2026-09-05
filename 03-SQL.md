# 1. Create

## 1.1 Create database

## 1.2 Create table

# 2. Insert, Select, Update, Delete

## 2.1 Insert
## 2.2 Select
## 2.3 Update
## 2.4 Delete


---


|||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||


---

# 1. Create

## 1.1 Create database

## 1.2 Create table

```sql
CREATE TABLE users (
    id SERIAL PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(255) UNIQUE NOT NULL,
    age INTEGER,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

# 2. Insert, Select, Update, Delete

## 2.1 Insert

```sql
-- Insert a single row
INSERT INTO users (name, email, age)
VALUES ('Alice Silva', 'alice@example.com', 28);

-- Insert multiple rows at once
INSERT INTO users (name, email, age)
VALUES 
    ('Bruno Costa', 'bruno@example.com', 34),
    ('Carla Dias', 'carla@example.com', 22);

-- Insert and return the generated row
INSERT INTO users (name, email, age)
VALUES ('Diego Melo', 'diego@example.com', 40)
RETURNING id, created_at;
```

## 2.2 Select

Retrieves data from a table.

```sql
-- Get all columns, all rows
SELECT * FROM users;

-- Get specific columns
SELECT name, email FROM users;
```

## 2.3 Update

## 2.4 Delete

