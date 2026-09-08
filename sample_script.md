# create role
  ```
  # CREATE ROLE testrole WITH LOGIN CREATEDB PASSWORD 'testpass';
  ```

# create database
  ```
  # CREATE DATABASE testdb OWNER testrole;
  ```


# create table
  ```
  $ psql testdb
  # CREATE TABLE member (id BIGINT PRIMARY KEY, name VARCHAR(20) NOT NULL);
  ```

# insert sample data
  ```
  $ psql -U testrole testdb
  # INSERT INTO member (id, name) SELECT i, 'member_' || i FROM generate_series(1, 1000) AS i;
  ```
