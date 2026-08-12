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
  # CREATE TABLE member (id SERIAL PRIMARY KEY, name VARCHAR(20) NOT NULL);
  ```

# insert sample data
  ```
  $ psql -U testrole testdb
  # INSERT INTO member (name) VALUES ('aaa');
  # INSERT INTO member (name) VALUES ('bbb');
  # INSERT INTO member (name) VALUES ('ccc');
  # INSERT INTO member (name) VALUES ('ddd');
  # INSERT INTO member (name) VALUES ('eee');
  ```
