Services: allow components [controllers/directives/filters/other services] to share code between them. 

To use a service, inject it into the component as a dependency. 

5 different kinds of services: 
* value - returns a value
* factory - allows us to inject a function instead of a variable. 
* service - produces a service by invoking a constructor with the new operator. 
* provider - most verbose w/ most abilities; this is probably overkill for this project. 
* constant - like value, except it's available in both config and run phases. 

[Built-in services](https://docs.angularjs.org/api/ng/service) already exist. 

Register a service exactly like you learned to register a controller in lesson 5 - call a function on the application module. 

`angular
         .module('blocJams')
         .factory('Fixtures', Fixtures);
 })`

This is a factory - if you want to create a different kind of service, use .provider(), .constant(), etc.
