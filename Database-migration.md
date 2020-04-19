## Liquibase
The Ader project uses a database migration framework called: <b>Liquibase</b>

### Liquibase offers the following functionalities:
* It allows us to create databaseChangelogs.
* databaseChangelogs can include changeSets, which are unique. Each changeSet has it's own id and author.
* Liquibase creates 2 new tables in the database: databasechangelog and databasechangeloglock, both of which are used to save and keep track of all the changesets that have been executed.
* Changesets that have been already executed, will never be executed again, and if their content changes, the application fails to start.
* All the changeSets are written in the XML format, following the standard Liquibase syntax.
* Liquibase offers the possibility to rollback. In case some operation in a changeSet failed to execute, the entire changeSet is rollback-ed. If the rollback is wrong, the application fails. It is possible to rollback a certain amount of changeSets and rollback to a specific date.
* Liquibase has good integration with Spring-boot and works out-of-the-box
* Each databaseChangelog is written in a separate file, and a master file is required to specify which databaseChangelogs will be executed.

### Add a new migration:
To add a new migration, go to:
`[ADER_ROOT_PATH]/Backend/src/main/resources/db/changelog/*`
<br>
Here, you will find the master file, and 2 folders: <b>ddl</b> and <b>dml</b>
<br>
The ddl folder contains migrations that affect the database schema itself (ex. CREATE TABLE, ALTER TABLE).
<br>
The dml folder contains migrations that only affect data (ex. INSERT, UPDATE, DELETE).
<br><br>
For writing the migration itself, you can check out the other migrations as an example, or read the [Liquibase documentation](https://www.liquibase.org/documentation/changes/index.html).
<br>
Depending on the change you want to make, add the migration in the appropriate folder.
<br>
Once you're done, don't forget to add the migration into the master file: `db.changelog-master.xml`