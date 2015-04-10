The unit tests are designed to test the SQLAlchemy models. They create an instance of the model and return it and check for accuracy. The unit tests check that user webapp can add and retrieve instances of the model using various filters, and ensure that a retrieval of a non-existent value correctly returns the value “None.”

There are a total of 42 tests for the 4 pillars and 10 API endpoints. This is exactly equal to 3 tests per item.

There currently exists an issue with the tests.py module where all of the API endpoints fail when the module is run standalone. The tests pass fine when the routing and regular application is initialized first, but seem to fail when the server is not running. A solution was not found in time for the deadline and thus it was deemed okay to simply require the tests to be run through the website.

Tests may be accessed [here](http://valar-morghulis.charuri.me/tests).