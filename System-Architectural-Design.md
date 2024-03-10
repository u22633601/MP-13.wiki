# Network Architecture Utilized 
## Client/Server Architecture( two-tier architecture)
This is a software architecture model that divides an application into two separate components, those components being the client and the server. Each component has its own distinct responsibilities while they interact with each other to fulfil the requirements of the application.
### o	Client
This component is the user facing part of the application and its responsible for interacting with the users and presenting information to them. Running on the users’ device and includes a user interface that allows users to enter data and interact with the application.
### o	Server
This is the backend component of the application, its main responsibility if processing requests from clients, executing the business logic while managing data. It will run on a remote server or cloud infrastructure which typically includes software components such as web servers, application servers and databases.
# Type of web application utilized
## Single Page Application
This type of web application or website will operate within a single HTMl page. Different from traditional web applications which typically navigate between multiple pages, an SPA will dynamically update the content of the page based on the user’s interaction without the need to reload the full page.
### Key Characteristics of SPAs
#### o	Single HTML Page
This single HTML page will be served as the container for the entire web application. It will be initially loaded into the browser and remain static throughout the user’s interaction with the application.
#### o	Dynamic Content Rendering
Due to the utilization of JavaScript frameworks such as Angular, React or Vue, there will be dynamically updated content on the page in response to the user’s actions. These actions are clicking on links, submitting forms or interacting with controls. This gives a fluid and seamless experience to the user without the need for page reloads.
#### o	Client-Side Routing
Implementation of client-side routing means that the applications routing logic is handled by JavaScript running in the browsers rather than by the servers. This ensures that the application responds to URL changes and renders the right content without making any additional requests to the server.
#### o	RESTful APIs
The use of Representational State Transfer APIs allows the there to be communication with the server, while exchanging data in JSON format.  Due to this there will be decoupling between the client-side and server-side components of the application. 
#### o	Asynchronous Loading
With the use of SPAs there will be resources loaded such as JavaScript files, CSS stylesheets, and data asynchronously to minimize page load times and improve performance. This is accomplished by lazy loading, where resources are loaded on-demand as needed.
#### o	Browser History Manipulation
With the use of SPAs there will be browser’s History API to manipulate the browser history and enable features like forward and backward navigation within the application without triggering a full page reload. This will means users experience a more native app.
