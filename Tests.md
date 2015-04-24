There are a total of 70 tests for the 5 pillars and 10 API endpoints. This is exactly equal to 3 tests per item, or 7 tests for 4 of the pillars in search.

The unit tests on the SQLAlchemy models create an instance of the model and return it and check for accuracy, create and commit to the database, and check what happens when an invalid model is selected. The unit tests check that user webapp can add and retrieve instances of the model using various filters, and ensure that a retrieval of a non-existent value correctly returns the value “None.”

The unit tests on the API endpoints check for a 200 response from the server, as well as that the endpoints return the correct type of object. They also check for 404 responses from invalid ids on the endpoints that take ids.

The unit tests for the search check for a 200 response on the server, that the search returns the correct type of object, that the object is not empty, and finally that the type of search that is being tested has been performed properly and is therefore returning the correct objects expected from the search. 

Tests may be accessed [here](http://valar-morghulis.charuri.me/tests).