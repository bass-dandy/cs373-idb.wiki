#Search

##What to do
Our search function is done very simply. We were able to add a simple search bar that we put on the top of the page, and by typing a query in, we return back any relevant information that applies to the query. The user can do a search by either pressing enter or clicking on the search icon. 

##How we do it
Our search engine looks at our artist model, our release model, and our label model and returns the results according to the search. Our search is not case sensitive, so we are able to return results despite varying capitalizations. Our search function also implements regular expressions, which will allows for queries to be more flexible. We also use Marshmallow so that searches could done in terms of schemas.