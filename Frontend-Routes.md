The components of Prodigy are organized as seen below:

* `Root`
  * `App`
    * `NavBar` (there may be two bars)
    * `Main`
    * `Footer`

The following routes will render different components in the app

* `/`
* `/login`
* `/signup` (Sign-up may just be handled via pop-up, as done on Genius)
* `/users/:userId` (While Twitter & Genius use usernames, this route is taken for simplification)
* `/new` (Genius easily lets users add songs, but getting verified albums/artists is harder!)
* `/tracks/:trackId`
  * `TrackShow`
* `/artists/:artistId`
  * `ArtistShow`
* `/albums/:albumId`
  * `AlbumShow`

