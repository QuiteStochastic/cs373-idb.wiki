There are a total of 70 tests for the 5 pillars and 10 API endpoints. This is exactly equal to 3 tests per item, or 7 tests for 4 of the pillars in search.

The unit tests on the SQLAlchemy models create an instance of the model and return it and check for accuracy, create and commit to the database, and check what happens when an invalid model is selected. The unit tests check that user webapp can add and retrieve instances of the model using various filters, and ensure that a retrieval of a non-existent value correctly returns the value “None.”

The unit tests on the API endpoints check for a 200 response from the server, as well as that the endpoints return the correct type of object. They also check for 404 responses from invalid ids on the endpoints that take ids.

The unit tests for the search check for a 200 response on the server, that the search returns the correct type of object, that the object is not empty, and finally that the type of search that is being tested has been performed properly and is therefore returning the correct objects expected from the search. 

Tests may be accessed [here](http://valar-morghulis.charuri.me/tests).

Testing prooved to be a difficult thing to do properly. Much of this is noted in the Database section. The final solution to running the tests on the live server is to spawn a new process using the subprocess module and get the standard in and standard out of the process, and serve that as part of the page. This sidesteps the problems with the disjoint databases when running the tests through the live server.

A better solution would be to use the declarative extension for sqlalchemy, however this would require rewriting almost all of our models and routing functions since the procedure to do this is completely different from the standard way of writing a flask+SQLAlchemy application.