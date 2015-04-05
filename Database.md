# PostgreSQL Database

SQLAlchemy currently takes our Flask models and uses them to create tabled databases on the server. There are two databases created in FlaskApp.py: a test database and a main database. The test database is currently SQLite for timing reasons, but the main database is PostgreSQL.