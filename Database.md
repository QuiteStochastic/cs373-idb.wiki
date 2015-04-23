SQLAlchemy currently takes our Flask models and uses them to create tabled databases on the server. There are two databases created in FlaskApp.py: a test database and a main database. The test database is currently SQLite for timing reasons, but the main database is PostgreSQL.

There are two databases utilized by this project, the production database and the testing database. The rationale behind this split is that the tests should manipulate the data in the database without perturbing the data the live site uses.

# <a name='ProductionDb'></a>Production Database

The database used by the live site is a PostgreSQL database named housedowning. The structure of this database is created by the flask plugin for SQLAlchemy utilizing the database models provided in the Models.py file. This database is where we persist the content for the site.

The data for this database is loaded into it initially from a series of csv files which mimic the layout of the database. This allowed other members of the team to work on entering information while the final structure of the database was being worked on.

There is an interesting bug in the SQLAlchemy module when utilizing a Postgres backend where calling the drop_all method does not do anything. As such, an alternative was developed where the tables were manually dropped. Ideally, this is only done rarely when the database schema changes. As such, the lack of flexibility was deemed a fair trade-off for being able to access this feature without directly accessing the postgres server.

# <a name='TestDb'></a>Test Database

The database used for testing is not a PostgreSQL database. This is because using the Postgres server caused tests to run very slowly; in the initial round of tests the database took over 6 seconds to run 12 tests. Since we are required to serve the results of running the tests on the live site, this was deemed to be an unacceptably long time to wait.

The final solution was to swap the database used by the test-suite to an in-memory SQLite database. This sped the tests up by a factor of 30x. Ideally this would not be needed, however postgresql does not provide a memory-only temporary database.

<s>Tests on the API use the live database instead of in-memory test database due to difficulties with combining unittest, Flask, and Flask-SQLAlchemy.</s>

All tests now use the in-memory database instead of live data; this allows for writing better tests since we can change the contents of the database to test edge cases not present in the live data.