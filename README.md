# Social Network Database (MySQL)

## Description

A MySQL database design exercise modeling a small Twitter-like social network, including users, profiles, tweets, likes, and follower relationships, with stored procedures for account creation and following.

## Technologies and Tools Used

- MySQL
- DDL with foreign keys and cascading deletes/updates
- Password hashing (`SHA2`)
- Stored procedures with parameters and local variables

## Main Features

- Five related tables: `users`, `profiles`, `tweets`, `likes`, `follows`
- Hashed password storage (SHA-256) instead of plain text
- Seed data: sample users, profiles, tweets, follows, and likes
- `createAccount` stored procedure to register a user and profile in one call
- `User_Follow` stored procedure to create a follow relationship, guarding against self-follows and unknown usernames
- Example queries (e.g., tweet counts per user)

## Project Structure / Files

| File | Description |
|---|---|
| `06-SocialDB.sql` | Full schema, seed data, and stored procedures |

> This file currently resides in the parent `SQL Projects` folder alongside other independent database projects (see `school-database-schema-design-mysql` and `school-database-mysql`). This README is staged here as the future root of its own repository.

## What This Project Demonstrates

Relational database design for a social-network domain: cascading foreign keys, secure password storage, and encapsulating business logic in stored procedures.

## How to Run

```bash
mysql -u <user> -p < "06-SocialDB.sql"
```
