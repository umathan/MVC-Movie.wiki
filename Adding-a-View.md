###1
 Shared View is the folder under which templates are created for the specific controller (HelloWorld) using Razor view engine. (Razor view engine is used to enhance syntax and for easy readability.)  Whenever a request is sent from the browser/url, index/ action method(in Home controller) is accessed by default to respond the HTTP request.  In the index method, ActionResult is used to return a method rather than primitives like string/void etc.,  and Shared View template is used to generate HTML response to the browser..  Shared View templates has cshtml extension and it can be accessed by any of the other folders in the application.  Whenever changes are made in the shared view folder, the changes are reflected in other folders of the application automatically. 
_Layout.cshtml in Shared folder under View is used in MVCMovie application.

###2
Data from Controller is passed to View through ViewDataDictionary.  The data in ViewData is wrapped by ViewBag for simpler syntax. is wrapped packed in ViewBag object and is passed to the View automatically.  The View then displays data as HTML to the user.

###3
The @html is used to generate the contents of the title element through the ActionLink method.  ActionLink  is the method used to call the name which calls the index action in the HelloWorld Controller.  

