SQLAlchemy currently takes our Flask models and uses them to create tabled databases on the server. There are two databases created in FlaskApp.py: a test database and a main database. The test database is currently SQLite for timing reasons, but the main database is PostgreSQL.

There are two databases utilized by this project, the production database and the testing database. The rationale behind this split is that the tests should manipulate the data in the database without perturbing the data the live site uses.

It used to be that the test database was only used when the tests were run standalone, though that has now changed; the live server will utilize both databases.

# <a name='ProductionDb'></a>Production Database

The database used by the live site is a PostgreSQL database named housedowning. The structure of this database is created by the flask plugin for SQLAlchemy utilizing the database models provided in the Models.py file. This database is where we persist the content for the site.

The data for this database is loaded into it initially from a series of csv files which mimic the layout of the database. This allowed other members of the team to work on entering information while the final structure of the database was being worked on.

There is an interesting bug in the SQLAlchemy module when utilizing a Postgres backend where calling the drop_all method does not do anything. As such, an alternative was developed where the tables were manually dropped. Ideally, this is only done rarely when the database schema changes. As such, the lack of flexibility was deemed a fair trade-off for being able to access this feature without directly accessing the postgres server.

# <a name='TestDb'></a>Test Database

The database used for testing is not a PostgreSQL database. This is because using the Postgres server caused tests to run very slowly; in the initial round of tests the database took over 6 seconds to run 12 tests. Since we are required to serve the results of running the tests on the live site, this was deemed to be an unacceptably long time to wait.

The final solution was to swap the database used by the test-suite to an in-memory SQLite database. This sped the tests up by a factor of 30x. Ideally this would not be needed, however postgresql does not provide a memory-only temporary database.

Tests on the API used to use the live database instead of in-memory test database due to difficulties with combining unittest, Flask, and Flask-SQLAlchemy. The problem lies in the SQLAlchemy wrapper for flask not directly supporting placing models in multiple databases in a single application. Further, routing in flask must be done with a Flask instance. So, since the routing methods are linked to the Flask application and the flask application doesn't support placing models in multiple databases, testing through the website requires.

This was fixed by spawning a subprocess each time the tests are run on the server and capturing it's output. This allowed a new flask instance to spin up, create it's standalone database, run the tests, and tear itself down without effecting the live server. This is probably a good example of a HACK.