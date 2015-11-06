#Model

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

###Artist Model
| Attribute | Type | Description |
|:-----|:------|:-----|
| id | Integer | Artist id |
| name | String | Artist name |
| bio | String | Biography about artist |
| large_image | String | Location of an associated large image |
| medium_image | String | Location of an associated medium image |
| small_image | String | Location of an associated small image |
| spotify_url | String | Where data came from |
| uri | String |  |

###Label Model
| Attribute | Type | Description |
|:-----|:------|:-----|
| id | Integer | Label id |
| name | String | Label name |
| bio | String | Biography about  |
| uri | String |  |
| photo | String | Location of an image of the label |

###Concert Model
| Attribute | Type | Description |
|:-----|:------|:-----|
| id | Integer | Concert id |
| location | String | Venue of concert |
| name | String | Concert name |
| date | Date | Date concert was performed |
| uri | String |  |

###Release Model
| Attribute | Type | Description |
|:-----|:------|:-----|
| id | Integer | Release id |
| year | String | Year of release |
| name | String | Release name |
| large_image | String | Location of an associated large image |
| medium_image | String | Location of an associated medium image |
| small_image | String | Location of an associated small image |
| spotify_url | String | Where data came from |
| uri | String | |
| type | String |  |

###Award Model
| Attribute | Type | Description |
|:-----|:------|:-----|
| id | Integer | Award id |
| year | String | Year award was given |
| name | String | Award name |
| uri | String |  |

###Song Model
| Attribute | Type | Description |
|:-----|:------|:-----|
| id | Integer | Artist id |
| lyrics | String | Lyrics of song |
| name | String | Artist name |
| disk_number | Integer | Disk number that song is on |
| track_number | Integer | Position of song on a track |
| Duration | Integer | Duration of song |
| preview_url | String | Location of sound bite |
| spotify_url | String | Where data came from |
| uri | String |  |