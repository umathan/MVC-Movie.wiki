
###1.	How does your DBContext derived class find the database?
Entity Framework uses connection string to connect DBContex derived class to the database.  If a connection string is not created, a default local database is created to connect to the database.

###2.	 Where are the connectionStrings stored?
The connection strings are added in the web.config file located under the MVCMovie.(App_Data).  The connection string should be named as same as the object context class and should be stored with .mdf extension.

###3.	What is the format for a connection string?
<add name="MovieDBContext"    connectionString="Data Source=(LocalDB)\v11.0;AttachDbFilename=|DataDirectory|\Movies.mdf;Integrated Security=True" providerName="System.Data.SqlClient"
/>

