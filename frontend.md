# Front End
## <a name='ApplicationTemplate'></a>Application Template
	
The website template was created using HTML, CSS, and the Bootstrap framework. On each page, there is a persistent navigation bar on the top of the page, along with large banners for the splash page and each of the pillars. Bootstrap’s convenient gridding system was used to aesthetically display the pillars and their items in rows of three circles. There is breadcrumb on each page to help indicate which page the user is on. The templates for each pillar item are dynamically populated with Javascript and displays an image, its attributes, description, and a link to the source of information. The About page has an title panel that has a sub-panel, introducing the tools that the team used. Under the intro panel, two rows of three members each displayed, separated into front-end and back-end teams. The circles of the team members can be clicked into to view more details. Details include: Bio, Responsibilities, and Stats(Number of commits and issues).

## <a name='Setup'></a>Setup	

Currently imported css and js files via CDN:

	shift.css (codecademy font)
	boostrap.min.css
	boostrap-theme.min.css
	jquery.min.js
	bootstrap.min.js

Local css and js files:

	housedowning.css
	business-frontpage.css

The JavaScript files are imported at the bottom of layout.html so the page can load faster and to ensure that the DOM loads before any JavaScript action is executed.

## <a name='TemplateInheritance'></a>Template Inheritance 
Under the ‘templates’ directory, ‘layout.html’ defines a persistent navbar and links to the necessary .css and .js resources. Every other template extends ‘layout.html’ and is characterized by a business-header (akin to Bootstrap’s Jumbotron) with a tagline and background corresponding to the page’s content. 

## <a name='Routing'></a>Routing Functions with Flask
The functions in ‘FlaskApp.py’ are responsible for generating and then serving the web application’s pages. This is accomplished through Flask’s render_template() method which accepts a template and any number of keyword arguments to be passed to the template. Each function is further bound to a URL by a route() decorator. The URL can also be made dynamic by allowing variable parts delimited by angle brackets. The current application utilizes this by accepting an integer id in the URL that is then passed by name to the resulting page. For example:
@app.route('/characters/<char_id>')

The char_id is an integer that corresponds to a primary key in the active model and is used to correctly index into a JSON object obtained from an API GET request. Note that the JSON response begins indexing at 0 while char_id begins at 1. To adjust for this discrepancy, the char_id is decremented by one prior to any interaction with the JSON object. 

Each model or pillar has its own template (e.g., ‘characters.html’) where entities are displayed in a grid layout. For the time being, outgoing links to individual character pages are hardcoded with the variable ‘id’. The resulting URL is dynamic (e.g., ‘characters/2’) and the elements on the subsequent page are populated based off of the integer argument ‘id’. The elements being populated are referenced via the DOM with the getElementById() method.
