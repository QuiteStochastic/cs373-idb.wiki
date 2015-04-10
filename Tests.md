There are a total of 42 tests for the 4 pillars and 10 API endpoints. This is exactly equal to 3 tests per item.

The unit tests on the SQLAlchemy models create an instance of the model and return it and check for accuracy, create and commit to the database, and check what happens when an invalid model is selected. The unit tests check that user webapp can add and retrieve instances of the model using various filters, and ensure that a retrieval of a non-existent value correctly returns the value “None.”

The unit tests on the API endpoints check for a 200 response from the server, as well as that the endpoints return the correct type of object. They also check for 404 responses from invalid ids on the endpoints that take ids.

There currently exists an issue with the tests.py module where all of the API endpoints fail when the module is run standalone. The tests pass fine when the routing and regular application is initialized first, but seem to fail when the server is not running. A solution was not found in time for the deadline and thus it was deemed okay to simply require the tests to be run through the website.

Tests may be accessed [here](http://valar-morghulis.charuri.me/tests).