## <a name='ApplicationTemplate'></a>Application Template
	
The website template was created using HTML, CSS, and the Bootstrap framework. On each page, there is a persistent navigation bar on the top of the page, along with large banners for the splash page and each of the pillars. Bootstrap’s convenient gridding system was used to aesthetically display the pillars and their items in rows of three circles. A button is placed on the top right of the items that allow for toggling between the more visual grid view and the more representative table view. There is a breadcrumb on each page to display the user's progression up to the current page. The templates for each pillar are dynamically populated with JavaScript and display an image, attributes, description, and a link to the source of information. The About page displays the team members and their corresponding bio and stats. Beneath that are a list of the tools used in the development of the website.

## <a name='Setup'></a>Setup	

.css and .js files currently imported via CDN:

    boostrap.min.css
    bootstrap.min.js
    boostrap-theme.min.css
    jquery.min.js
    shift.css (Codecademy font)

Local .css and .js files:

    housedowning.css
    tools.css
    app.js
    pulldata.js
    smoothscroll.js
    jquery-latest.js
    jquery.tablesorter.js
    toggle.js


The JavaScript files are imported at the bottom of layout.html so the page can load faster and to ensure that the DOM loads before any JavaScript action is executed.

## <a name='TemplateInheritance'></a>Template Inheritance 
Under the ‘templates’ directory, ‘layout.html’ defines a persistent navbar and links to the necessary .css and .js resources. Every other template extends ‘layout.html’ and is characterized by a business-header (akin to Bootstrap’s Jumbotron) with a tagline and background corresponding to the page’s content. 

## <a name='Routing'></a>Routing Functions with Flask
The functions in ‘FlaskApp.py’ are responsible for generating and then serving the web application’s pages. This is accomplished through Flask’s render_template() method which accepts a template and any number of keyword arguments to be passed to the template. Each function is further bound to a URL by a route() decorator. The URL can also be made dynamic by allowing variable parts delimited by angle brackets. The current application utilizes this by accepting an integer id in the URL that is then passed by name to the resulting page. For example:
@app.route('/characters/<char_id>')

The char_id is an integer that corresponds to a primary key in the active model and is used to correctly index into a JSON object obtained from an API GET request. Note that the JSON response begins indexing at 0 while char_id begins at 1. To adjust for this discrepancy, the char_id is decremented by one prior to any interaction with the JSON object. 

## <a name='PillarTemplate'></a>List Template
Each model or pillar has its own template (e.g., ‘characters.html’) where entities are displayed in either a grid or table view, both of which are explained in more detail later. Both views are populated through JavaScript, where any pre-rendered elements are referenced via the DOM with the getElementById() method. 

First, an AJAX request is made to the API to fetch the appropriate entities. We then iterate over the resulting JSON object and grab the attributes we want to display. Subsequent HTML elements are created dynamically with JavaScript methods such as createElement(), createTextNode(), and setAttribute(). These elements are then appended to the document with appendChild(). Resulting URLs are dynamic (e.g., ‘characters/2’) and the elements on this next page are populated based off of the integer argument ‘id’. 

## <a name='EntityTemplate'></a>Single Item Template

Single items are displayed with their corresponding image, some attributes, and a description. There are also several lists at the bottom representing an entity's one-to-many or many-to-many relationships with entities from other pillars. All of these elements are made linkable and populated with JavaScript.

## <a name='grid_view'></a>Grid View

By default, the model pages display their underlying entries in a grid view. This minimalist view presents only an image and the entry's name underneath. It is meant to be a simple and more visual representation of the model. All of the images reside in a local directory and are fetched through an endpoint. 

## <a name='table_view'></a>Table View

In addition to the grid view, there is also a dynamic table view that places more emphasis on the data. The rows correspond to model entries while the columns correspond to attributes. JavaScript populates the table by setting the innerHTMLs for elements named according to id. JavaScript is used to link each table row to their corresponding pages by grabbing the href link from the row upon clicking and launching it.

Clicking on the header for any column sorts it and then rearranges the rows in the table accordingly. This sorting is accomplished through a jQuery plugin called <em>tablesorter</em> that enables client-side table-sorting without having to refresh the page. Documentation for this plugin can be found <a href="http://tablesorter.com/docs/">here</a>.

## <a name='toggle_views'></a>Toggle Views

Two buttons at the top-right of the page enable toggling between the two views. The toggling interaction is produced with some simple JavaScript that appends or removes a 'hide' class between the two views that uses CSS to remove the display of the class. 

## <a name='pythian_api'></a>Pythian API

For the third phase, we had to exercise another group's API. <a href="http://104.239.139.162/">Team Pythian</a> created an olympic database populated with information on individual athletes, countries, events, and sports. We chose to determine the male and female from each country who held the most medals (regardless of rank). Results were displayed in a sortable table, with the following columns: "Country", "Male Name", "Male Total" (i.e., total number of all medals for that particular male athlete), "Female Name", and "Female Total".