#API
Currently, we have endpoints for listing each of the models, as well as grabbing specific elements. The following are the endpoints that are available:
* /api/artists/
* /api/artists/{int:id}
* /api/artists/{string:artistName}
* /api/songs/{int:id}
* /api/songs/{string:songName}
* /api/awards/{id}
* /api/concerts/{id}
* /api/labels/
* /api/labels/{int:id}
* /api/labels/{string:labelName}
* /api/releases/
* /api/releases/{int:id}
* /api/releases/{string:releaseName}

###/api/artists/
This API endpoint returns a list of artists. The server responds with a JSON array with JSON objects representing the artist model.
###/api/artists/{int:id}
This API endpoint uses an artist ID to return a single artist with all of its corresponding information.
###/api/artists/{string:artistName}
This API endpoint uses an artist name, rather than its ID, to return a single artist with all of its corresponding information.
###/api/songs/{int:id}
This API endpoint uses a song ID to return a single song with all of its corresponding information.
###/api/songs/{string:songName}
This API endpoint uses a song name, rather than a song ID, to return a single song with all of its corresponding information.
###/api/awards/{id}
This API endpoint uses an award ID to return a single award with all of its corresponding information.
###/api/concerts/{id}
This API endpoint uses a concert ID to return a single concert with all of its corresponding information.
###/api/labels/
This API endpoint returns a list of labels. The server responds with a JSON array with JSON objects representing the label model.
###/api/labels/{int:id}
This API endpoint uses a label ID to return a single label with all of its corresponding information.
###/api/labels/{string:labelName}
This API endpoint uses a label name, rather than a label ID, to return a single label with all of its corresponding information.
###/api/releases/
This API endpoint returns a list of releases. The server responds with a JSON array with JSON objects representing the release model.
###/api/releases/{int:id}
This API endpoint uses a release ID to return a single release with all of its corresponding information.
###/api/releases/{string:releaseName}
This API endpoint uses a release name, rather than a release ID, to return a single label with all of its corresponding information.