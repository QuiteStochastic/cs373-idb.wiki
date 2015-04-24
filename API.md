Currently there are API endpoints for listing each of the models, as well as endpoints for getting individual elements from each model listing.

* /api/characters
* /api/characters/{id}
* /api/episodes
* /api/episodes/{id}
* /api/events
* /api/events/{id}
* /api/locations
* /api/locations/{id}
* /api/organizations
* /api/organizations/{id}
* /api/search?query={string}

For the endpoints that do not take an id as a further parameter, the server responds with a JSON array with JSON objects representing the models. The data in these objects is truncated to fields which are stored directly in the model itself.

For the API endpoints which take an id argument, the data is returned as a JSON object representing the full set of data for the object. All one-to-many and many-to-many relationships are expanded in this instance.

The initial version of the site ran off of a mock-up of the API on Apiary instead of the server the website was hosted on. The apiary mock up of the API can be accessed programmatically by sending requests to http://private-e1914-valarmorghulis.apiary-mock.com

Current versions of the site provide a live API which can be queried in real-time.

### <a name='Endpoints'></a>/api/characters

This API endpoint returns a list of characters with truncated information. Since the description of a character may be arbitrarily long, and there may be many entries in the characters many-to-many relationships, including these for every single character would cause the json returned by this endpoint to be extremely large. As such, these entries in the model are not included.

### /api/characters/{id}

This API endpoint returns a single character with all information for that character. This includes several entries which significantly increase the size of the response.

If the argument is an invalid ID this endpoint returns a 404 response.

### /api/episodes

This API endpoint returns a list of episodes with truncated information. Since the description of an episode may be arbitrarily long, and there may be many entries in the episodes many-to-many relationships, including these for every single episode would cause the json returned by this endpoint to be extremely large. As such, these entries in the model are not included.

### /api/episodes/{id}

This API endpoint returns a single episode object which includes all the information stored in the Episode model. All many-to-many relationships are expanded as lists of truncated information.

If the id argument is invalid this endpoint returns a 404 error code.

### /api/events

This API endpoint returns a list of events with truncated information. Since the description of an event may be arbitrarily long, and there may be many entries in the events many-to-many relationships, including these for every single event would cause the json returned by this endpoint to be extremely large. As such, these entries in the model are not included.

### /api/events/{id}

This API endpoint returns a single event object which includes all the information stored in the Event model. All many-to-many relationships are expanded as lists of truncated information.

If the id argument is invalid this endpoint returns a 404 error code.

### /api/locations

This API endpoint returns a list of locations with truncated information. Since the description of a location may be arbitrarily long, and there may be many entries in the locations many-to-many relationships, including these for every single location would cause the json returned by this endpoint to be extremely large. As such, these entries in the model are not included.

### /api/locations/{id}

This API endpoint returns a single location object which includes all the information stored in the Location model. All many-to-many relationships are expanded as lists of truncated information.

If the id argument is invalid this endpoint returns a 404 error code.

### /api/organizations

This API endpoint returns a list of organizations with truncated information. Since the description of an organization may be arbitrarily long, and there may be many entries in the organizations many-to-many relationships, including these for every single organization would cause the json returned by this endpoint to be extremely large. As such, these entries in the model are not included.

### /api/organizations/{id}

This API endpoint returns a single organization object which includes all the information stored in the Organization model. All many-to-many relationships are expanded as lists of truncated information.

If the id argument is invalid this endpoint returns a 404 error code.

### <a name='Search'></a>/api/search?query={string}

This API endpoint returns a list of all pages which match the search term in some way. The results are returned as an object with three properties; resultCount, results and searchterm. The resultCount property is an integer which is the number of results in the list of results. The searchterm is the exact string used for the query. The results property is a list of results ordered by relevance.

The relevance of the search terms is defined by the ordering:
* Exact Name Match
* Fuzzy Name Match
* AND Name Match
* Fuzzy Description Match
* AND Description Match
* OR Name Match
* OR Description Match

This means that all items whos name matchs the search term exactly show up first in semi-arbitrary order. After that, any items whos name fuzzily matches the search term, and so on. In this context, a fuzzy match is defined as the SQL operations:

`LIKE "%"+searchterm+"%"`

The AND matches are matches for which every single term shows up somewhere in the searched column, and the OR matches only stipulate that some of the terms show up.

## <a name='Difficulties'></a>Difficulties

Because we are aiming to provide an API that can be accessed by outside servers, the API endpoints needed to be marked in some way to allow for cross site requests. Flask does not natively support this, so an additional module was added to the project called Flask-Cors. Flask-Cors allows marking individual routing functions with a simple decorator which does exactly what we need.

Unfortunately, there is a bug in the current Werkzeug module for python3. When using certain extensions Werkzeug would cause unrelated errors about missing modules that were not being used. For example, the first such error was that were were missing TKinter, which is a GUI platform based on GTK. The solution for this problem was to install another module, watchdog.

## <a name='Serialization'></a>Serialization

Serialization is done in Models.py.  Most fields in the json objects are the same as columns in the database, and so it is an easy matter to access.  Each model has a serialize method some of which allow for a briefer version of the data, for use in relationship data.  More complex many to many relationships are serialized by calling the model's serialization method with brief=True.  


## <a name='Examples'></a>Examples

### <a name='CharactersExamples'></a>Character Listing

	GET
	/api/characters
	Response 200
	[
	 {"character_id" : 1, 
	  "character_firstname" : "Robert",
	  "character_lastname" : "Baratheon",
	  "character_gender" : "Male",
	  "character_religion": "Faith of the Seven",
	  "character_status": "Deceased",
	  "character_description": "..." },
	 {"character_id" : 2,
	  "character_firstname" : "Cersei",
	  "character_lastname" : "Lannister",
	  "character_gender" : "Female",
	  "character_religion": null,
	  "character_status": "Alive",
	  "character_description": "...”},
	 ...
	]

### <a name='OrganizationExamples'></a>Organization Listing

	GET
	/api/organizations
	Response 200
	[
	 {"org_id" : 1,
	  "org_name" : "House Arryn",
	  "leader_id" : null,
	  "org_type" : "House",
	  "loc_id" : 5,
	  "org_description" : "..."},
	  ...
	]

### <a name='LocationsExamples'></a>Location Listing

	GET
	/api/locations
	Response 200
	[
	{"location_id" : 1,
	 "location_name" : "Braavos",
	 "location_superior" : "Free Cities",
	 "location_type" : "City",
	 "organization_id" : null,
	 “location_description" : "..."},
	{“location_id" : 2,
	 “location_name" : "Casterly Rock",
	 “location_superior" : "Westerlands",
	 “location_type" : "House Seat",
	 “organization_id" : 6,
	 “location_description" : "..."},
	...
	]

### <a name='EpisodesExample'></a>Episode Listing

	GET
	/api/events
	Response 200
	[
	{"event_id" : 1,
	“event_name" : "The Battle of Blackwater Bay",
	“event_type" : "Battle",
	"location_id" : 7,
	"event_description" : "....."}
	,
	{"event_id" : 2,
	"event_name" : "The Battle of Castle Black",
	"event_type" : "Battle",
	"location_id" : 3,
	"event_description" : "”},
	…
	]

### <a name='CharactersExamples'></a>Character Listing
        GET 
        /api/episodes
        Response 200
	[
        {"name": "Winter is Coming",
        "season": 1, "ep_id": 1, 
        "episode_number": 1}
        ,
        {"name": "The Kingsroad",
        "season": 1, 
        "ep_id": 2, 
        "episode_number": 2},
        …
        ]
