# PostgreSQL

Relational database fundamentals and PostgreSQL administration.

## Quick reference
- Use least-privilege roles, parameterized SQL, and transactions.
- Use `EXPLAIN` and current planner/vacuum guidance to diagnose performance.
- Automate backups and test restores.

## Contents

- [PostgreSQL 19 highlights](#postgresql-19-highlights)
- [SQL and data modeling](#sql-and-data-modeling)
- [Performance and operations](#performance-and-operations)
- [Security and upgrades](#security-and-upgrades)
- [Original notes](#original-notes-retained)

## Notes

```sh
psql -h localhost -U app_user -d app_db
```

Inside `psql`: `\l` lists databases, `\dt` lists tables, `\d table_name` describes a table, and `\q` exits.

### PostgreSQL 19 highlights

As of 2026-11-28, PostgreSQL 19 is the current major release (released 2026-11-19). Read the complete release notes and test application/extension compatibility before upgrading.

- `REPACK` reorganizes table contents and reclaims space; `REPACK (CONCURRENTLY)` is designed to avoid blocking reads and writes.
- Planner improvements include `pg_plan_advice` and `pg_stash_advice` extensions; benchmark and review plans rather than forcing plans blindly.
- Logical replication can replicate sequence values and can be enabled without a server restart when `wal_level` is already `replica`.
- `WAIT` supports read-your-writes consistency on standbys.
- Autovacuum adds parallel index processing and prioritization; continue monitoring vacuum health and table bloat.
- Other improvements include I/O worker scaling and faster foreign-key checks.

### SQL and data modeling

- Use primary keys, `NOT NULL`, `CHECK`, `UNIQUE`, and foreign keys to keep valid data in the database.
- Use `jsonb` when flexible document fields are useful and you need indexing/operators; use relational columns for core constraints and joins.
- Use CTEs (`WITH`) to name query stages and window functions for per-group calculations without collapsing rows.
- `MERGE` performs conditional insert/update/delete based on a source-to-target match:

```sql
MERGE INTO inventory AS target
USING incoming AS source ON target.item_id = source.item_id
WHEN MATCHED THEN
  UPDATE SET quantity = source.quantity
WHEN NOT MATCHED THEN
  INSERT (item_id, quantity) VALUES (source.item_id, source.quantity);
```

### Performance and operations

- Use `EXPLAIN` for estimates; `EXPLAIN (ANALYZE, BUFFERS)` executes the query and reports actual work, so use care with mutations and expensive production queries.
- Choose indexes to match filters, joins, and ordering. B-tree is the common default; GIN/GiST suit specific data/operators. Indexes add write and storage cost.
- Keep statistics current with `ANALYZE`; understand autovacuum before changing its settings.
- Use `pg_dump`/`pg_dumpall` for logical backups as appropriate; verify restores, retention, and recovery time.

### Security and upgrades

Use separate login roles and ownership roles, grant only required schema/table privileges, use TLS for remote connections, and store passwords in a secret manager. PostgreSQL 19 upgrades from older majors require a supported migration method such as `pg_upgrade`, dump/restore, or logical replication; test the procedure and rollback plan.

## Documentation
- [PostgreSQL current documentation](https://www.postgresql.org/docs/current/)
- [PostgreSQL 19 release notes](https://www.postgresql.org/docs/19/release-19.html)
- [`MERGE` reference](https://www.postgresql.org/docs/current/sql-merge.html)
- [Upgrading a PostgreSQL cluster](https://www.postgresql.org/docs/current/upgrading.html)

> Check the linked documentation for the version used by your project; framework commands and behavior may change between releases.

## Original notes (retained)

> Original notes retained. Installation paths and the `pg_config` output below are from older versions; check current package and server documentation before use.

-- Postgresql is an open-source Object-Relational Database Management System (ORDBMS). This means that, similar to Object-Oriented
   programming languages, objects, classes, and inheritance are supported by PostgreSQL
-- PostgreSQL is preferred when a high level of security is required and the number of transactions or queries is large.
-- MySQL is a purely relational database. PostgreSQL, on the other hand, is an object-relational database. This means that in
   PostgreSQL, you can store data as objects with properties.
-- Object identifiers (OIDs) are used internally by PostgreSQL as primary keys for various system tables.
-- By default, the Postgresql database listens on port 5432


-- Install on ubuntu
	sudo apt-get install postgresql
	sudo apt-get install php-pgsql
	php -m | grep pgsql  -> pdo_pgsql and pgsql

	pg_config  -> show pgsql details
	pg_config --version  -> PostgreSQL 14.9 (Ubuntu 14.9-0ubuntu0.22.04.1)


-- sudo service postgresql status && sudo service postgresql restart


### PostgreSQL Command Line Tool
sudo -u postgres psql
create pass  -> \password postgres
connect to created database -> \c project;


https://www.cherryservers.com/blog/how-to-install-and-setup-postgresql-server-on-ubuntu-20-04
https://vegibit.com/how-to-use-postgresql-with-php/
https://www.postgresqltutorial.com/postgresql-php/
https://www.postgresqltutorial.com/postgresql-getting-started/
