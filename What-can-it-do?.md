- Talk with different databases. Out of the box support is available for Android's SQLite & JDBC
- An easy way to express how domain models are mapped to tables
- A type-safe way to insert into, update, delete from & query the tables

## What can it not do?
**Falkon isn't a traditional ORM (object relational mapping)**. Although it does a great job at OM (object mapping), relationships aren't taken care of i.e., foreign fields are not automatically converted into foreign objects. This makes sure that not a lot of unneeded data is loaded from the db (in case of a lengthy chain of foreign fields) and forces the user to think about writing queries that just loads what they want (hopefully)
