### 1. Default Route in an MVC Application.

A new controller (HelloWorld) is created and the default action is set to to the index method.  So when the HelloWorld method is called from the url, it goes to index action by default (without mentioning about index in url) and displays the message in the HTML on the webpage.

Example for {Controller, action, id} is {HelloWorld, index, 3}

### 2. Default controller is HelloWorld and action is index.


### 3. Parameters can be passed either through query strings or through route data. 
 Following the ? character, parameters can be passed through query strings and each parameter is separated by &. The type of parameters is mentioned in the action(method) in the controller.
example - http:/localhost:xxxx/Helloworld/Welcome?name=abc&&number=4
 The default route can be set through route data in RouteConfig.cs class under App-Start folder. To add more than 2 parameters, a new mapRoute method can be created and all the parameters can be mentioned there.  example - url: "{controller}/{action}/{name}/{id}" .  All these parameters can be passed in the url. 