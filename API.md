#API

##API Design
We want a very simple, yet flexible API that revolves around GETs. We should be able to get by an ID and also a string which would result in a query search in our prospective database.

##API Endpoints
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

##Example
Basic format of API: /{model_name}/{id or underscore_string}

So for example: Let's say we want the song "Bad Blood" by Taylor Swift that currently resides in our database.

We would make the API call GET /song/Bad_Blood
or if we know the id (00001) we would call GET /song/00001

Our response would be:

```json
        {
            "id": 0001,
            "name": "Bad Blood",
            "lyrics": "'Cause, baby, now we got bad blood\nYou know it used to be mad love\nSo take a look what you've done\n'Cause, baby, now we got bad blood\nHey\n\nNow we got problems\nAnd I don't think we can solve them\n\nYou made a really deep cut\nAnd, baby, now we got bad blood\nHey\n\nDid you have to do this? I was thinking that you could be trusted\nDid you have to ruin what was shiny? Now it's all rusted\nDid you have to hit me, where I'm weak? Baby, I couldn't breathe\nAnd rub it in so deep, salt in the wound like you're laughing right at me\n\nOh, it's so sad to think about the good times, you and I\n\n'Cause, baby, now we got bad blood\nYou know it used to be mad love\nSo take a look what you've done\n'Cause, baby, now we got bad blood\nHey\nNow we got problems\nAnd I don't think we can solve them\nYou made a really deep cut\nAnd, baby, now we got bad blood\nHey\n\nDid you think we'd be fine? Still got scars on my back from your knife\nSo don't think it's in the past, these kinda wounds they last and they last.\nNow did you think it all through? All these things will catch up to you\nAnd time can heal but this won't, so if you're coming my way, just don't\n\n\nOh, it's so sad to think about the good times, you and I\n\n\n'Cause, baby, now we got bad blood\nYou know it used to be mad love\nSo take a look what you've done\n'Cause, baby, now we got bad blood\nHey\nNow we got problems\nAnd I don't think we can solve them\nYou made a really deep cut\nAnd, baby, now we got bad blood\nHey\n\nBand-aids don't fix bullet holesn\You say sorry just for show\nIf you live like that, you live with ghosts (ghosts)\nBand-aids don't fix bullet holes (hey)\nYou say sorry just for show (hey)\nIf you live like that, you live with ghosts (hey)\nMhmmm\nIf you love like that blood runs cold\n\n'Cause, baby, now we got bad blood\nYou know it used to be mad love (mad love)\nSo take a look what you've done\n'Cause, baby, now we got bad blood\nHey\nNow we got problems\nAnd I don't think we can solve them (think we can solve them)\nYou made a really deep cut\nAnd, baby, now we got bad blood\n(Hey)\n'Cause, baby, now we got bad blood\nYou know it used to be mad love\nSo take a look what you've done (look what you've done)\n'Cause, baby, now we got bad blood\nHey\nNow we got problems\nAnd I don't think we can solve them\nYou made a really deep cut\nAnd, baby, now we got bad blood\nHey",
            "artist": [00001, 00002],
            "release": [00001, 000004]
        }
```