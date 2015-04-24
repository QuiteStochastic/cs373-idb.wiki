There are four primary models: character, organization, location, and event. There are one-to-one, one-to-many, and many-to-many relationships between these models. Each row in each model can be uniquely referenced by an integer ‘id’ primary key.

![Flask Model/Database UML](http://yuml.me/de038a3c9)

## <a name="Character"></a>Character Model
The ‘Character’ model has a many-to-many relationship with every other primary model. Every character can visit many locations, affiliate with many organizations, and participate in many events. These many-to-many relationships are represented by the junction tables ‘Visitor’, ‘Membership’, and ‘Participant’ respectively. The ‘Character’ model further defines two one-to-one relationships with ‘Location’: location of birth and location of death.
Attributes of a character are:
<table>
  <tr>
    <td>Attribute</td>
    <td>Type</td>
    <td>Description</td>
  </tr>
  <tr>
    <td>char_id</td>
    <td>Integer</td>
    <td>The primary key of the character, used as an index by the API</td>
  </tr>
  <tr>
    <td>char_firstname</td>
    <td>String</td>
    <td>The first name of the character</td>
  </tr>
  <tr>
    <td>char_lastname</td>
    <td>String</td>
    <td>The last name of the character</td>
  </tr>
  <tr>
    <td>alias</td>
    <td>String</td>
    <td>Any aliases the character may have.</td>
  </tr>
  <tr>
    <td>gender</td>
    <td>String</td>
    <td>The gender of the character ("Male" or "Female")</td>
  </tr>
  <tr>
    <td>religion</td>
    <td>String</td>
    <td>The religion the character is a member of</td>
  </tr>
  <tr>
    <td>status</td>
    <td>String</td>
    <td>If the character is alive, dead, or is of unknown status.</td>
  </tr>
  <tr>
    <td>description</td>
    <td>String</td>
    <td>A short blurb about the character describing who they are and what they've done.</td>
  </tr>
</table>

## <a name="Episode"></a>Episode Model
The ‘Episode‘ model represents a single episode of the show. It shares a one-to-many relationship with the ‘Event‘ model. An episode can involve many events, but events are limited to a single episode.

Attributes of Episode are:

<table>
  <tr>
    <td>Attribute</td>
    <td>Type</td>
    <td>Description</td>
  </tr>
  <tr>
    <td>ep_id</td>
    <td>Integer</td>
    <td>The primary key of the episode table.</td>
  </tr>
  <tr>
    <td>name</td>
    <td>String</td>
    <td>The name of the episode</td>
  </tr>
  <tr>
    <td>season</td>
    <td>Integer</td>
    <td>The season number</td>
  </tr>
  <tr>
    <td>episode number</td>
    <td>Integer</td>
    <td>The episode number inside the season.</td>
  </tr>
  <tr>
    <td>description</td>
    <td>String</td>
    <td>A short summary of the episode.</td>
  </tr>
</table>

## <a name="Event"></a>Event Model
The ‘Event’ model has many-to-many relationships with the ‘Character’ and ‘Organization’ models as described above. It also has a foreign key ‘loc_id’, indicating where the event took place. 

<table>
  <tr>
    <td>Attribute</td>
    <td>Type</td>
    <td>Description</td>
  </tr>
  <tr>
    <td>event_id</td>
    <td>Integer</td>
    <td>The primary key.</td>
  </tr>
  <tr>
    <td>name</td>
    <td>String</td>
    <td>The name of the event.</td>
  </tr>
  <tr>
    <td>event_type</td>
    <td>String</td>
    <td>The type of the event.</td>
  </tr>
  <tr>
    <td>description</td>
    <td>Type</td>
    <td>A short description of what the event is.</td>
  </tr>
  <tr>
    <td>location_id</td>
    <td>Integer</td>
    <td>The id of the location this event occured at.</td>
  </tr>
  <tr>
    <td>location</td>
    <td>Relationship: Location</td>
    <td>A Flask relationship which links to the location object for this event.</td>
  </tr>
  <tr>
    <td>episode_id</td>
    <td>Integer</td>
    <td>The id of the episode this event occured in.</td>
  </tr>
  <tr>
    <td>episode</td>
    <td>Relationship: Episode</td>
    <td>A Flask relationship which links to the episode object for this event.</td>
  </tr>
  <tr>
    <td>characters</td>
    <td>Relationship : list [Character]</td>
    <td>A Flask relationship which results in a list of Characters who participated in this event.</td>
  </tr>
  <tr>
    <td>organizations</td>
    <td>Relationship: list [Organization]</td>
    <td>A Flask relationship which results in a list of Organizations which participated in this event.</td>
  </tr>
</table>

## <a name="Location"></a>Location Model
The ‘Location’ model has a many-to-many relationship to the ‘Character’ model. It also has a one-to-one relationship to itself, where any location has a superior location.

<table>
  <tr>
    <td>Attribute</td>
    <td>Type</td>
    <td>Description</td>
  </tr>
  <tr>
    <td>loc_id</td>
    <td>Integer</td>
    <td>Primary key</td>
  </tr>
  <tr>
    <td>name</td>
    <td>String</td>
    <td>The name of the location.</td>
  </tr>
  <tr>
    <td>loc_type</td>
    <td>String</td>
    <td>The type of location.</td>
  </tr>
  <tr>
    <td>description</td>
    <td>String</td>
    <td>A short description of this location</td>
  </tr>
  <tr>
    <td>superior_loc_id</td>
    <td>Integer</td>
    <td>The id of the location which contains this location.</td>
  </tr>
  <tr>
    <td>superior_loc</td>
    <td>Relationship: Location</td>
    <td>A Flask relationship which results in the Location object corresponding to superior_loc_id</td>
  </tr>
  <tr>
    <td>characters</td>
    <td>Relationship: list [Character]</td>
    <td>A list of characters who visited this location.</td>
  </tr>
</table>

## <a name="Membership"></a>Membership Model
The Membership model was originally going to be an auxillary junction table, but was modified to be a model when we started tracking information pertaining to a characters membership in an organization.

Attributes of Membership are:

<table>
  <tr>
    <td>Attribute</td>
    <td>Type</td>
    <td>Description</td>
  </tr>
  <tr>
    <td>member_id</td>
    <td>Integer</td>
    <td>Primary Key</td>
  </tr>
  <tr>
    <td>rank</td>
    <td>String</td>
    <td>The rank the character holds in this organization</td>
  </tr>
  <tr>
    <td>Active</td>
    <td>Boolean</td>
    <td>If the membership is active as of the latest episode.</td>
  </tr>
  <tr>
    <td>character_id</td>
    <td>Integer</td>
    <td>Foreign Key to Character; the character in this membership.</td>
  </tr>
  <tr>
    <td>character</td>
    <td>Relationship: Character</td>
    <td>A Flask relationship which resolves to the Character object for character_id</td>
  </tr>
  <tr>
    <td>org_id</td>
    <td>Integer</td>
    <td>Foreign Key to Organization; the organization for this membership.</td>
  </tr>
  <tr>
    <td>org</td>
    <td>Relationship: Organization</td>
    <td>A Flask relationship which resolves to the Organization object for org_id</td>
  </tr>
</table>

## <a name="Organization"></a>Organization Model
The ‘Organization’ model shares a many-to-many relationship with the ‘Event’ and ‘Character’ models. Any event can involve many organizations, and an organization can partake in many events. Furthermore, an organization can have many members, and a character can be affiliated with many organizations.

<table>
  <tr>
    <td>Attribute</td>
    <td>Type</td>
    <td>Description</td>
  </tr>
  <tr>
    <td>org_id</td>
    <td>Integer</td>
    <td>Primary Key</td>
  </tr>
  <tr>
    <td>name</td>
    <td>String</td>
    <td>The name of the organization</td>
  </tr>
  <tr>
    <td>org_type</td>
    <td>String</td>
    <td>The type of organization.</td>
  </tr>
  <tr>
    <td>description</td>
    <td>String</td>
    <td>A short description of the organization.</td>
  </tr>
  <tr>
    <td>location_id</td>
    <td>Integer</td>
    <td>Foreign Key for Location; the location that this organization is based out of.</td>
  </tr>
  <tr>
    <td>location</td>
    <td>Relationship: Location</td>
    <td>A Flask relationship which resolves to the location object for location_id.</td>
  </tr>
  <tr>
    <td>leader_id</td>
    <td>Integer</td>
    <td>Foreign Key for Character; represents the leader of the organization.</td>
  </tr>
  <tr>
    <td>leader</td>
    <td>Relationship: Character</td>
    <td>A Flask relationship which resloves to the character object for character_id.</td>
  </tr>
</table>

## Junction Tables

The junction tables are defined in Model.py as Flask tables. These tables participate in relationships between the main models through the Flask Relationship class's secondary attribute.

### Participant
<table>
  <tr>
    <td>Attribute</td>
    <td>Type</td>
    <td>Description</td>
  </tr>
  <tr>
    <td>char_id</td>
    <td>Integer</td>
    <td>Foreign Key to the Character table</td>
  </tr>
  <tr>
    <td>event_id</td>
    <td>Integer</td>
    <td>Foreign Key to the Event table</td>
  </tr>
</table>
The participant table joins the character and event tables.

### Party
<table>
  <tr>
    <td>Attribute</td>
    <td>Type</td>
    <td>Description</td>
  </tr>
  <tr>
    <td>org_id</td>
    <td>Integer</td>
    <td>Foreign Key to the Organization table</td>
  </tr>
  <tr>
    <td>event_id</td>
    <td>Integer</td>
    <td>Foreign Key to the Event table</td>
  </tr>
</table>
The party table joins the organization and event tables.

### Visitor
<table>
  <tr>
    <td>Attribute</td>
    <td>Type</td>
    <td>Description</td>
  </tr>
  <tr>
    <td>char_id</td>
    <td>Integer</td>
    <td>Foreign Key to the Character table</td>
  </tr>
  <tr>
    <td>loc_id</td>
    <td>Integer</td>
    <td>Foreign Key to the Location table</td>
  </tr>
</table>
The visitor table joins the location and event tables.