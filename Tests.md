# Testing

## Phase 1 Testing:
Testing for phase one revolved around making sure the models work as intended. This entails making sure whenever we query our database, we get what we're expecting to get. So for now our tests our fairly straight forward, we did three types of tests: query by id, query by string (search), and a query where we expect to get nothing.

Here are some examples:

Query by id:

```python

def test_artist_by_id(self):
        db.session.add(Artist(name="Taylor Swift"))
        db.session.commit()

        artist = Artist.query.get(1)
        self.assertEquals(artist.name == "Taylor Swift")

```

Query by String:

```python
ef test_song_by_name(self):
        db.session.add(Artist(name="Kendrick Lamar"))
        db.session.add(Song(name="m.A.A.d City", lyrics="Lyrics", artist=[2]))
        db.session.commit()

        song = Song.query.filter_by(name="m.A.A.D City").first()
        self.assertEquals(song.name, "m.A.A.D City")
        self.assertEquals(song.lyrics, "Lyrics")
        artist = Artist.query.get(song.artist[0])
        self.assertEquals(artist.name, "Kendrick Lamar")
```

Query expecting nothing:

```python
def test_label_not_available(self):
        label = Label.query.filter_by(name="Barclay Records").first()
        self.assertIsNone(label)
```

We felt like these were enough to test for because we plan on getting from the database rather frequently so making sure our database is giving us correct data on a query is essential. These tests also show that adding is working successfully which is another plus.

## Phase 2 Testing:

## Future Testing
For future testing, we plan on testing more functionalities of the databases. The main focus, however, will be testing our designed API calls. This testing will be slightly similar to the phase one testing but will be different in how we get out data. We will need to do the API calls ourselves which return a JSON object that we can easily parse using the Python JSON libraries. Once we have this object parsed into a more readable format we will test in a similar way as we did for our models (ie comparing fields and making sure it is what we expect.

With proper testing our website will be the very best with hopefully zero bugs! We hope to achieve the best possible testing standards!
