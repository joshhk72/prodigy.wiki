The components of Prodigy are organized as seen below:

* `Root`
  * `App`
    * `NavBar` (there may be two bars)
    * `Main`
    * `Footer`

The following routes will render different components in the app

* `/`
  * `TrackIndex`
* `/login`
  * `SessionForm`
* `/signup` (Sign-up may just be handled via pop-up, as done on Genius)
  * `SessionForm`
* `/users/:userId` (While Twitter & Genius use usernames, this route is taken for simplification)
  * `ProfileComponent`
  * `AnnotationIndex`
  * `ContributionIndex` (called "suggestions" on Genius)
* `/new` (Genius easily lets users add songs, but getting verified albums/artists is harder!)
  * `TrackForm`
* `/tracks/:trackId`
  * `TrackShow`
* `/artists/:artistId`
  * `ArtistShow`
* `/albums/:albumId`
  * `AlbumShow`

Notes

* While Genius has questions, answers, transcriptions, and "pyongs" as well, these are not prioritized for implementation at the moment.
* `/` will be different from the home page of Genius (since the site also has news & features as well!). 
