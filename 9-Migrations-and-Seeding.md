###1.	What is the method that creates the initial values in the database?
 
   Seed Method creates the initial values in the database.

###2.	Why is it important to ensure that records are added only when they do not already exist? Under what conditions would records already exist?

The records exist after the first migration that creates the database, and the seed method runs with every migration.  It is important to ensure that the records are added only when they do not already exist because, it will override the existing information created in the database.

###3.	What two methods must you run to migrate your database both forward and backward?

The up and down methods of the McvMovie.Migrations file
