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

**Explanation:**\
It is the first step in backend setup. Each application typically has
its own database to ensure proper isolation and organization of data.

**SQL Example:**

``` sql
CREATE DATABASE moviedb;
```

**Visualization:**

    PostgreSQL Server
    │
    ├── moviedb

------------------------------------------------------------------------

### Database Structure Planning (Movie Database Structure)

**Definition:**\
Database structure planning involves identifying entities and organizing
them into separate tables with relationships.

**Explanation:**\
Instead of storing everything in one table, data is split logically.
This improves scalability, performance, and maintainability.

Example structure:

    moviedb
    │
    ├── actors
    ├── directors
    ├── movies
    ├── movies_revenues
    ├── movies_actors

------------------------------------------------------------------------

### Creating Sample Database "mydata"

**Definition:**\
A sample database is used for development and testing purposes.

**Explanation:**\
It allows engineers to test schema and queries without affecting
production data.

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

### Install Sample Data

**Definition:**\
Installing sample data means inserting example records into tables.

**Explanation:**\
This helps test queries and relationships.

**SQL Example:**

``` sql
INSERT INTO actors (id, name, country)
VALUES (1, 'Tom Hanks', 'USA');
```

**Table Visualization:**

actors

  id   name        country
  ---- ----------- ---------
  1    Tom Hanks   USA

------------------------------------------------------------------------

# 1.2 Table Creation and Structure

Foundation of relational database modeling.

------------------------------------------------------------------------

### Create Tables (Creating actors table)

**Definition:**\
A table stores structured data in rows and columns.

**Explanation:**\
Each table represents one entity like actors or movies.

**SQL Example:**

``` sql
CREATE TABLE actors (
    id SERIAL PRIMARY KEY,
    name TEXT,
    country TEXT
);
```

**Visualization:**

actors

  id   name        country
  ---- ----------- ---------
  1    Brad Pitt   USA

------------------------------------------------------------------------

### Creating directors table

**Definition:**\
Stores director information.

**SQL Example:**

``` sql
CREATE TABLE directors (
    id SERIAL PRIMARY KEY,
    name TEXT
);
```

**Visualization:**

directors

  id   name
  ---- -------------------
  1    Christopher Nolan

------------------------------------------------------------------------

### Creating movies table with foreign key

**Definition:**\
Foreign key connects one table with another.

**Explanation:**\
Ensures movies reference valid directors.

**SQL Example:**

``` sql
CREATE TABLE movies (
    id SERIAL PRIMARY KEY,
    title TEXT,
    director_id INT REFERENCES directors(id)
);
```

**Visualization:**

movies

  id   title       director_id
  ---- ----------- -------------
  1    Inception   1

------------------------------------------------------------------------

### Creating movies_revenues table

**Definition:**\
Stores revenue details of movies.

**SQL Example:**

``` sql
CREATE TABLE movies_revenues (
    movie_id INT REFERENCES movies(id),
    revenue NUMERIC(12,2)
);
```

**Visualization:**

movies_revenues

  movie_id   revenue
  ---------- ---------------
  1          829895144\.00

------------------------------------------------------------------------

### Creating Junction Tables

**Definition:**\
Junction table connects two tables in many-to-many relationship.

**SQL Example:**

``` sql
CREATE TABLE movies_actors (
    movie_id INT REFERENCES movies(id),
    actor_id INT REFERENCES actors(id)
);
```

**Visualization:**

movies_actors

  movie_id   actor_id
  ---------- ----------
  1          1

------------------------------------------------------------------------

### Modify Tables

**Definition:**\
Modify tables to add or update structure.

**SQL Example:**

``` sql
ALTER TABLE actors ADD COLUMN age INT;
```

**Visualization:**

actors

  id   name        country   age
  ---- ----------- --------- -----
  1    Brad Pitt   USA       58

------------------------------------------------------------------------

### Rename Column

``` sql
ALTER TABLE actors RENAME COLUMN name TO full_name;
```

------------------------------------------------------------------------

### Change Column Type

``` sql
ALTER TABLE actors ALTER COLUMN age TYPE BIGINT;
```

------------------------------------------------------------------------

### Delete Tables

**Definition:**\
Removes table permanently.

**SQL Example:**

``` sql
DROP TABLE movies_revenues;
```

**Visualization:**

Before:

    actors
    directors
    movies
    movies_revenues

After:

    actors
    directors
    movies

------------------------------------------------------------------------

# Summary

Database is a container.\
Tables store structured data.\
Foreign keys create relationships.\
Junction tables manage many-to-many relationships.\
ALTER modifies tables.\
DROP deletes tables.

This forms the foundation of PostgreSQL backend database design.
