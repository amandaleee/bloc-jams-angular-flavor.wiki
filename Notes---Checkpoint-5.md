### Checkpoint 5: 
[https://docs.angularjs.org/guide/scope](Scope) is an object that refers to the application model - can watch/manipulate data and propagate events. 

[https://en.wikipedia.org/wiki/Business_logic](Business logic) handles the way data is transformed, calculated, and routed to people/software; it encompasses process, procedure, user flow, states, etc. We deal with business logic in the __controllers__.

Use controllers for: 
- initializing the state of the $scope object
- adding behavior to the $scope object
[Don't manipulate the DOM with a controller; use a directive for that. Coming back to that in a future checkpoint.]

.controller() method takes 2 params: .controller('ControllerName', ControllerCallback); 
--> Callback executes when the controller is initialized. 

In the controller - there's a .module() method similar to module method in app.js, but doesn't need a second argument [which in app.js is the array of dependencies - this has already been set]. 

[Angular Expressions info](https://docs.angularjs.org/guide/expression#angular-expressions-vs-javascript-expressions)

[Angular global function component reference](https://docs.angularjs.org/api/ng/function)


In the assignment, where I used ng-repeat for the songs in the album page, I originally wrote: 
 {{ album.albumData.songs[{{$index}}].title }}
This is probably okay but overly verbose. By using ng-repeat="song in album.albumData.songs", the scope object repeated is the song. So song.title is best. 
