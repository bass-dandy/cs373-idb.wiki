#Search

##What to do
Searching for information using our search bar is very easy. The search bar is located at an easily accessed on the navigation bar located at the top. To use our search bar, just type a query into the search bar and click the search icon or hit enter. We were also able to add a drop-down functionality that shows possible results based on what the user has typed in the search box so far. The user can then click on these recommendations to take them directly to an artist page, release page, or label page. Users can search for information relating to an artist, a release, or a label.

##How we do it
Our search function is done very simply. We were able to add a simple search function to our website by using html to add a search box and icon on the navigation bar. After entering a query, we search our artist model, our release model, and our label model and return results according to the input of the search box.

We were able to make searching more flexible by making the search box case insensitive, so results would be able to output artists, releases, and labels despite differences in capitalization. We also use regular expressions in our search bar so that we can return several relevant results, rather than doing an explicit search for an identical key. We also use Marshmallow so that searches could done in terms of schemas.

We also implemented the drop-down list by searching for possible results by comparing possible results  with what the user has typed in the search box so far. This drop-down list is also organized by artists, labels, and releases to make the list more organized.