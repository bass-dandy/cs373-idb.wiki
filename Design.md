#Design

##Model Design

There are three main models that we started with: Labels, Artists, Releases. We decided to expand that out a little further to really become a mecca for music. As of now our models our Labels, Artists, Releases, Songs, Awards, and Concerts.
![](http://yuml.me/diagram/scruffy/class/%5BArtist%5D,%20%5BLabel%5D,%20%5BConcert%5D,%20%5BRelease%5D,%20%5BAward%5D,%20%5BSong%5D,%20%5BArtist%5D++-0..*%5BLabel%5D,%20%5BArtist%5D%3C1..*-0..*%3E%5BConcert%5D,%20%5BArtist%5D%3C1..*-0..*%3E%5BRelease%5D,%20%5BArtist%5D%3C1..*-0..*.%5BAward%5D,%20%5BRelease%5D%3C1..*-0..*%5BSong%5D.png)

While everything is subject to change we expect our models to be pretty resistant to change after phase one.

###Many-to-Many
Our diagram shows that there are a couple many-to-many relationships in our database.  
* Artist to Release: This relationship is many-to-many because artists generally have many different releases, and releases always have at least one artist, with the possibility of having multiple artists associated with the release as contributing artists.

* Artist to Concert: This relationship is many-to-many because artists usually perform at many concerts throughout their career, and concerts can have multiple artists performing at the venue.

###One-to-Many
There are several one-to-many relationships that can be seen in the diagram.
* Song to Release: This relationship is one-to-many because one song can be a part of multiple releases, but a release cannot have multiples of the same song.

* Award to Artist: This relationship is one-to-many because an award can be given to multiple artists due to the notion of contributing artists, but artists cannot be given the same award.

* Label to Artist: This relationship is one-to-many because a record label can be a giant company that works with many different artists, while an artist is obligated to work for a single record label due to their contract.


##API Design
We want a very simple, yet flexible API that revolves around GETs. We should be able to get by an ID and also a string which would result in a query search in our prospective database.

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