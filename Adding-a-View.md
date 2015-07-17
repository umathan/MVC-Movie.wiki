###1
 View is the folder under which templates are created for controller using Razor view engine.  By default, index action is accessed to respond to HTML request.  In the index method, ActionResult is used instead of a string and View is returned.  
Shared folder under View has _Layout.cshtml folder 

###2
Data from controller is packed in ViewBag object and is passed to the View automatically.  The View then displays data as HTML to the user.

###3
The @html is used to generate the contents of the title element through the ActionLink method.  ActionLink  is the method used to call the name which calls the index action in the HelloWorld Controller.  

