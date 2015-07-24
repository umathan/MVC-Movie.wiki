### 1.	How does the application indicate that a movie is not found?
It is indicated by HTTPNotFound error message.

###2.	How does the application confirm delete operations?
Before deleting the movie, the find function in the Details method makes sure the movie is in the database.  If not, it would result in database error.
public ActionResult Details(int? id)
{
    if (id == null)
    {
        return new HttpStatusCodeResult(HttpStatusCode.BadRequest);
    }
    Movie movie = db.Movies.Find(id);
    if (movie == null)
    {
        return HttpNotFound();
    }
    return View(movie);
}

Also, in the webpage, when a movie is selected to delete, it is confirmed by asking “Are you sure you want to delete this?”  before deleting the movie.

###3.	How do you create an Action Method whose name does not match the Action URL?
By adding the ActionName(“Delete”) attribute to the DeleteConfirmed method.
