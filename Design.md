# API

Currently, there are 4 API endpoints:

Characters:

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

Organizations:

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

Locations:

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

Events:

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

Each endpoint returns a JSON list of JSON objects. The JSON objects in the list each represent one character, organization, location, or event respectively, and each object will have a number of fields. 

Eventually, we will allow the API user to get each character, organization, location, or event individually, parameterized by the object’s ID. For example, a GET on /api/events/1 will return only the following JSON object:

	{"event_id" : 1,
	 “event_name" : "The Battle of Blackwater Bay",
	 “event_type" : "Battle",
	 "location_id" : 7,
	 "event_description" : "....."}

This feature however is not yet implemented.

Additionally, our API currently runs on Apiary, not off of our own server. The domain name to use is: http://private-e1914-valarmorghulis.apiary-mock.com. Eventually when we write up the API on our own server, this will be our own website that runs on Rackspace.

# PostgreSQL db

SQLAlchemy currently takes our Flask models and uses them to create tabled databases on the server. There are two databases created in FlaskApp.py: a test database and a main database. The test database is currently SQLite for timing reasons, but the main database is PostgreSQL. 