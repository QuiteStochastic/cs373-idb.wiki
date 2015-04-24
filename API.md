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

### /api/characters

This API endpoint returns a list of all chacters available in the database. The data returned for each character is truncated to remove data which would cause the response to be extremely long.

### /api/characters/{id}

This API endpoint returns a single character with all information for that character. This includes several entries which significantly increase the size of the response.

If the argument is an invalid ID this endpoint returns a 404 response.

### /api/episodes

This API endpoint returns a list of episodes with truncated information. Since the description of an episode may be arbitrarily long, and there may be many entries in the episodes many-to-many relationships, including these for every single episode would cause the json returned by this endpoint to be extremely large. As such, these entries in the model are not included.

### /api/episodes/{id}

This API endpoint returns a single episode object which includes all the information stored in the Episode model. All many-to-many relationships are expanded as lists of truncated information.

If the id argument is invalid this endpoint returns a 404 error code.

### /api/events

### /api/events/{id}

### /api/locations

### /api/locations/{id}

### /api/organizations

### /api/organizations/{id}

## /api/search?query={string}

## Difficulties

Because we are aiming to provide an API that can be accessed by outside servers, the API endpoints needed to be marked in some way to allow for cross site requests. Flask does not natively support this, so an additional module was added to the project called Flask-Cors. Flask-Cors allows marking individual routing functions with a simple decorator which does exactly what we need.

Unfortunately, there is a bug in the current Werkzeug module for python3. When using certain extensions Werkzeug would cause unrelated errors about missing modules that were not being used. For example, the first such error was that were were missing TKinter, which is a GUI platform based on GTK. The solution for this problem was to install another module, watchdog.

## Serialization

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

### <a name='EventsExample'></a>Event Listing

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
