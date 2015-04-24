## <a name="ProjectDesign"></a>Project Design and Planning 
<table><tr><td>Trello</td><td><a href="https://trello.com/b/GUfjBcIM/got-project">got-project</a></td></tr><tr><td>Apiary</td><td><a href="https://app.apiary.io/valarmorghulis/editor">Valar Morghulis</td></tr><tr><td>Yuml</td><td><a href="http://yuml.me/edit/277a9959">Class Diagram</td></td></tr></table>
Trello is a flexible and visual way to manage and organize projects. A team was created with a Project board. Within the board, there are lists of roles with their corresponding tasks. The lists are: API, Pillars, Back-end, Front-end, UML Diagram, etc. Trello boards allowed the team to make group decisions with its voting feature. Each card may also be assigned to one or more organization member to alert them of their roles. Some offline meetings were decided on the Trello boards.

Apiary was used to mock-up our API before writing it for our application.

## <a name="Communication"></a>Communication
<table><tr><td>Slack</td><td><a href="https://house-downing.slack.com">house-downing</a></td></tr></table> 
		
Slack is a platform for slick team communication and allows for easy sharing of resources within teams. There are team channels for: #api, #back-end, #front-end, #general, #report, etc. Discussion is modularized, and members can easily reference channels relevant to them. Slack data may also be exported as resource review and access. Searching for resources and discussion is also fast and simple. Slack allows for integration of third-party tools, such as GitHub, into the team channels, letting the channel automatically pull activity and information from the tool. 

## <a name="VersionControl"></a>Version Control & Issue Tracking 
<table><tr><td>GitHub</td><td><a href="https://github.com/QuiteStochastic/cs373-idb">cs373-idb</a></td></tr></table>

GitHub is a web-based Git repository service. It is primarily being used as version control for the source code and issue tracking for bugs and implementation. Github allows all members to access and modify the source code from any location. The graphical user interface of the website allows other developers to easily view stats and information about the repository, such as programming language written in, commits, changes, issues, and contributors. The API created on Apiary is connected to the GoT Project repository. The project currently only works on the master branch. There is a .gitignore file in the root folder that hides the excess files were produced from compiling the code.

## Continuous Integration
<table><tr><td>Travis CI</td><td><a href="https://travis-ci.org/QuiteStochastic/cs373-idb">cs373-idb</a></td></tr></table>

Travis CI is a continuous integration system that links in easily to GitHub.  It automatedly pulls the latest version of the project, builds it in accordance to given specifications, and runs the tests.  Travis CI allows us to know right away if any change was made that broke the build.  Travis CI requires a .travis.yml file in the top level directory to tell it what language to use and how to run the test script.  Additionally, there is a requirements.txt file that tells Travis CI what components it needs to properly build the project.  