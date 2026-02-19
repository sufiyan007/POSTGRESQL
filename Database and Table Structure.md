# PostgreSQL Database Fundamentals

------------------------------------------------------------------------

# 1. Database Fundamentals

## 1.1 Database and Schema Creation

Core database initialization lifecycle.

------------------------------------------------------------------------

### Create Database

**Definition:**\
A database is a container that stores all related tables, data, and
objects for an application.

**SQL Example:**

``` sql
CREATE DATABASE moviedb;
```

**Visualization:**

    PostgreSQL Server
    │
    ├── moviedb

------------------------------------------------------------------------

### Creating Sample Database "mydata"

**SQL Example:**

``` sql
CREATE DATABASE mydata;
```

**Visualization:**

    PostgreSQL Server
    │
    ├── moviedb
    ├── mydata

------------------------------------------------------------------------

# 1.2 Table Creation and Structure

------------------------------------------------------------------------

### Creating actors table

**SQL Example:**

``` sql
CREATE TABLE actors (
    id SERIAL PRIMARY KEY,
    name TEXT,
    country TEXT,
    age INT
);
```

**Visualization:**

  id   name        country   age
  ---- ----------- --------- -----
  1    Brad Pitt   USA       58

------------------------------------------------------------------------

### Creating directors table

``` sql
CREATE TABLE directors (
    id SERIAL PRIMARY KEY,
    name TEXT
);
```

**Visualization:**

  id   name
  ---- -------------------
  1    Christopher Nolan

------------------------------------------------------------------------

### Creating movies table with foreign key

``` sql
CREATE TABLE movies (
    id SERIAL PRIMARY KEY,
    title TEXT,
    director_id INT REFERENCES directors(id)
);
```

**Visualization:**

  id   title       director_id
  ---- ----------- -------------
  1    Inception   1

------------------------------------------------------------------------

### Creating movies_revenues table

``` sql
CREATE TABLE movies_revenues (
    movie_id INT REFERENCES movies(id),
    revenue NUMERIC(12,2)
);
```

**Visualization:**

  movie_id   revenue
  ---------- ---------------
  1          829895144\.00

------------------------------------------------------------------------

### Creating junction table

``` sql
CREATE TABLE movies_actors (
    movie_id INT REFERENCES movies(id),
    actor_id INT REFERENCES actors(id)
);
```

**Visualization:**

  movie_id   actor_id
  ---------- ----------
  1          1

------------------------------------------------------------------------

### Modify table

``` sql
ALTER TABLE actors ADD COLUMN height NUMERIC(4,2);
```

**Visualization:**

  id   name        country   age   height
  ---- ----------- --------- ----- --------
  1    Brad Pitt   USA       58    1.80

------------------------------------------------------------------------

### Rename column

``` sql
ALTER TABLE actors RENAME COLUMN name TO full_name;
```

------------------------------------------------------------------------

### Change column type

``` sql
ALTER TABLE actors ALTER COLUMN age TYPE BIGINT;
```

------------------------------------------------------------------------

### Delete table

``` sql
DROP TABLE movies_revenues;
```

------------------------------------------------------------------------

# Summary

Database → container\
Table → stores structured data\
Foreign key → connects tables\
Junction table → handles many-to-many\
ALTER → modifies table\
DROP → deletes table
