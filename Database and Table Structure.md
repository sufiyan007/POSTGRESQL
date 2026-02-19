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

**Creating actors table**

This table stores actor information such as id, name, country, and age.
Each row represents one actor, and the id uniquely identifies each
actor. This table acts as the base entity for linking actors with
movies.

SQL:

CREATE TABLE actors ( id SERIAL PRIMARY KEY, name TEXT, country TEXT,
age INT );

Visualization:

  ---- ------------ --------- -----
  id   name         country   age

  1    Brad Pitt    USA       58
  ---- ------------ --------- -----

------------------------------------------------------------------------

**Creating directors table**

This table stores director information. Each movie references a director
from this table, ensuring proper separation and normalization of data.

SQL:

CREATE TABLE directors ( id SERIAL PRIMARY KEY, name TEXT );

Visualization:

  ---- ---------------------
  id   name

  1    Christopher Nolan
  ---- ---------------------

------------------------------------------------------------------------

**Creating movies table with foreign key**

This table stores movies and connects each movie to a director using a
foreign key. The foreign key ensures that every movie must reference a
valid director.

SQL:

CREATE TABLE movies ( id SERIAL PRIMARY KEY, title TEXT, director_id INT
REFERENCES directors(id) );

Visualization:

  ---- ----------- -------------
  id   title       director_id

  1    Inception   1
  ---- ----------- -------------

Relationship:

movies.director_id → directors.id

------------------------------------------------------------------------

**Creating movies_revenues table**

This table stores revenue data for each movie. Separating revenue
improves modular design and allows financial data to be managed
independently.

SQL:

CREATE TABLE movies_revenues ( movie_id INT REFERENCES movies(id),
revenue NUMERIC(12,2) );

Visualization:

  ---------- ---------------
  movie_id   revenue

  1          829895144\.00
  ---------- ---------------

------------------------------------------------------------------------

**Creating junction tables**

A junction table connects movies and actors in a many-to-many
relationship. This allows multiple actors to be linked to multiple
movies.

SQL:

CREATE TABLE movies_actors ( movie_id INT REFERENCES movies(id),
actor_id INT REFERENCES actors(id) );

Visualization:

  ---------- ----------
  movie_id   actor_id

  1          1
  ---------- ----------

This means actor 1 acted in movie 1.

------------------------------------------------------------------------

**Create and modify table using pgAdmin**

pgAdmin allows engineers to create and modify tables using a graphical
interface instead of SQL. This helps in development and debugging by
providing visual schema management. Engineers can add columns, change
datatypes, and manage constraints easily.

Example modification:

ALTER TABLE actors ADD COLUMN height NUMERIC(4,2);

Visualization:

  ---- ------------ --------- ----- --------
  id   name         country   age   height

  1    Brad Pitt    USA       58    1.80
  ---- ------------ --------- ----- --------

------------------------------------------------------------------------

**Rename, delete, change column type**

Tables evolve as business requirements change. Engineers can rename
columns for clarity, delete unused columns, or change column datatypes
to support new requirements.

Rename column:

ALTER TABLE actors RENAME COLUMN name TO full_name;

Change datatype:

ALTER TABLE actors ALTER COLUMN age TYPE BIGINT;

Delete column:

ALTER TABLE actors DROP COLUMN height;

These operations help maintain flexible and scalable schema design.

------------------------------------------------------------------------

**Delete tables**

Deleting a table removes it completely from the database along with all
stored data. This is typically done when tables are no longer required.

SQL:

DROP TABLE movies_revenues;

Before:

actors\
directors\
movies\
movies_revenues

After:

actors\
directors\
movies

------------------------------------------------------------------------

DROP → deletes table
