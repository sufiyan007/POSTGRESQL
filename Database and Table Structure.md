# PostgreSQL Database Fundamentals --- Database and Table Structure

## Overview

In any backend system, the database acts as the persistent storage layer
responsible for safely storing, organizing, and retrieving application
data. PostgreSQL follows a hierarchical structure where the top level is
the **database**, and inside each database there are **schemas**, and
inside schemas there are **tables**. Tables are the core units that
store actual business records such as users, orders, or movies.

When designing a system, backend engineers first create a database, then
define tables, and establish relationships between them. This process
ensures data integrity, scalability, and efficient querying.

------------------------------------------------------------------------

## Database Creation and Structure Planning

A database represents a logical container that groups related tables and
objects. For example, in a movie application, the database may contain
tables such as actors, directors, movies, and revenues.

Creating a database is typically the first step in initializing a
backend system. This allows separation of environments such as
development, testing, and production.

### Example Query

``` sql
CREATE DATABASE moviedb;
```

This command creates a new database called `moviedb` which will store
all movie-related data.

------------------------------------------------------------------------

## Table Creation and Structure

Tables represent structured storage composed of rows and columns. Each
column defines a specific attribute, such as actor name or movie title,
and each row represents one record.

A well-designed table ensures:

-   Clear data organization
-   Fast query performance
-   Strong data integrity
-   Scalability for large systems

For example, creating an actors table:

``` sql
CREATE TABLE actors (
    id SERIAL PRIMARY KEY,
    name TEXT NOT NULL,
    birth_date DATE,
    country VARCHAR(50)
);
```

This table stores actor details. The `id` uniquely identifies each
actor, while other fields store descriptive information.

------------------------------------------------------------------------

## Visual Representation of the Actors Table

After inserting sample data:

``` sql
INSERT INTO actors (name, birth_date, country)
VALUES ('Leonardo DiCaprio', '1974-11-11', 'USA');
```

The table will look like this:

  id   name                birth_date   country
  ---- ------------------- ------------ ---------
  1    Leonardo DiCaprio   1974-11-11   USA

Each row represents a real-world entity stored in structured form.

------------------------------------------------------------------------

## Table Relationships and Foreign Keys

Modern backend systems rely on relationships between tables. For
example, a movies table may reference directors using a foreign key.

Example:

``` sql
CREATE TABLE movies (
    id SERIAL PRIMARY KEY,
    title TEXT NOT NULL,
    director_id INT REFERENCES directors(id),
    release_date DATE
);
```

This ensures that every movie is linked to a valid director, enforcing
relational integrity.

------------------------------------------------------------------------

## Table Modification and Management

Backend engineers frequently modify tables as system requirements
evolve. PostgreSQL supports operations such as renaming columns,
changing data types, and deleting tables.

Example:

``` sql
ALTER TABLE actors ADD COLUMN height NUMERIC(4,2);
```

This command adds a new column to store actor height.

------------------------------------------------------------------------

## Backend Engineering Perspective (FAANG-level mindset)

From a production standpoint, database and table creation are critical
because they define how efficiently the system scales. Proper schema
design ensures:

-   Fast query execution
-   Strong data consistency
-   Efficient indexing and search
-   Safe concurrent access

Poor schema design can cause performance bottlenecks, slow queries, and
data corruption.

Backend engineers must think in terms of:

-   Data relationships
-   Query patterns
-   Index strategy
-   Data integrity

This foundational layer directly impacts the performance and reliability
of large-scale systems such as Netflix, Amazon, or Instagram.

------------------------------------------------------------------------

## Summary

The database serves as the top-level container, while tables store
structured data in rows and columns. Proper creation and planning of
databases and tables ensures scalable and reliable backend systems.
PostgreSQL provides powerful tools to define tables, enforce
relationships, and safely manage data throughout the application
lifecycle.
