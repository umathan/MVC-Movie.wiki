###1.	Does the Search Function use a Get or Post? Why?

The search function uses the Get method.   Http Get is used because we are just searching the information and not changing any that is already in the database.

###2. How does the controller filter the movie results?
A User Interface (UI) is used to help the users filter/search the movies instead of asking the user to type it in the URL.  The results are filtered by using LINQ queries.

###3. How does the controller know if the user just pressed search ( or looking at all the movies?)

By using either HTTP Get or Post method, the search string information is sent to the server through a form field value.
In the Index.cshtml under View, 
	@using (Html.BeginForm()){    
         <p> Title: @Html.TextBox("SearchString") <br />   
         <input type="submit" value="Filter" /></p> 
        }
An opening <form> tag is created by Html.BeginForm helper and this allows the form to post to itself whenever the user clicks the Filter button.

