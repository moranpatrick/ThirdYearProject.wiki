### An Ionic application is broken down into five pieces.
* Views
* Controllers
* Services/Factories
* App Configuration
* Directives

### Views
Views refer to html templates and are usually stored in the templates folder of your application. The view is where the markup of your page lives.

### Controllers
Controllers do all the heavy lifting in your application as they control the flow of logic. Controllers handle the binding of templates to the view.

### Services/Factories
Services and factories are the data layer of an Ionic app. The controller can request data from either services or factories.

### App configuration
App configuration configures the application. It handles the routing, states and connecting controllers to their templates. This is achieved using the $stateProvider. A default route for the application is usually specified. 

### Directives 
