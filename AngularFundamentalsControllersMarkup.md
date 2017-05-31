# Controllers & Markup
Download any Angular version [from here](https://code.angularjs.org/). Current stable release of April 2017 is 1.6.4. Small applications should use a single module.

install from root app node where package.json resides
```sh
npm install
```
individual install, creates a _node_modules_ directory
```sh
npm install express@4.13.0 body-parser@1.13.1
```

**/scripts/web-server.js**
```js
var express = require('express');
var path = require('path');
var app = express();
var rootPath = path.normalize(__dirname+'/../');
app.use (express.static(rootPath+'/app'));
app.listen(8080);
```

from the bash shell, run node, serve a static file
```sh
server.sh
```

**iis**, physical path: $PathToDemo/app, site name: DemoApp, port: 8080. When started, uris `http://localhost:8080/img/profile.jpg` and `http://localhost:8080/img/angularjs-logo.png` should display images.

## Scope

We can't talk about controllers without talking about scope. So let's look at the relationship between controllers and scope. **A controller's primary responsibility is to create a scope object**. A _scope object_ is **how we communicate with the view**, and the scope is able to communicate with a few through a **two-way** _communication_. The **view can bind the properties and results of functions on the scope**, and **events on the view can call methods on a scope**. Data passes in this way _from the controller to the scope_, and _from the scope back and forth to the view_. The _scope is used to **expose** the model to the view_, but the scope is not the model. The model is the _data that is put into the scope_. If we want to modify the model, we can either **use methods that are on the scope to modify the model**, perhaps in response to events fired by the view, or using **two-way bindings** we can modify the model. In this way users through the view can make modifications to the model, or in other words can make modifications to the data. Let's review with a quiz. What is the primary responsibility of the controller? _Controllers primary responsibility is to create the scope_. Is the scope the model? No, the scope is not the model. _The scope merely contains the model_. Can the view bind to functions on the scope? _Yes, you can bind your view to both functions and properties on your scope object_.

## Controllers

**EventDetails.html**
1. Add inside `head` css for bootstrap and app
````htm
<link rel="stylesheet" href="/css/bootstrap.min.css" />
<link rel="stylesheet" href="/css/app.css" />
````
2. Add a `<div class="container">` directly to `body`
3. Add the event controller as `<div ng-controller="EventController">`
4. Add all necessary scripts to the end of body including `<script src="/js/controllers/EventController.js"></script>`
5. Angular ref `<script src="/lib/angular/angular.js"></script>`
6. `img ng-src`, `li ng-repeat="s in main.sessions"`, `ng-click`

**EventController.js** 
1. inside `{{ }}` evaluation. double curly brace
2. `$scope.upVoteSession = function(session) { session.upVoteCount++; };`


[[<<|Angular-Fundamentals]]