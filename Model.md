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

