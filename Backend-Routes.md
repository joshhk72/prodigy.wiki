# Backend Routes

## HTML
* GET / StaticPagesController#root

## API Endpoints
### **`users`**
* `GET /api/users` - returns user information for profile page and comments/contributions.
* `POST /api/users` - sign up

### **`session`**
* `POST /api/session` - log in
* `DELETE /api/session` - log out

### **`tracks`**
* `GET /api/tracks/:id` - returns track
* `POST /api/tracks` - creates track

### **`albums`**
* `GET /api/albums/:id` - returns album
* `GET /api/albums/tracks` - returns tracks for album
* `POST /api/albums` - creates album

### **`artists`**
* `GET /api/artists/:id` - returns artist
* `GET /api/artists/albums` - returns albums from the artist
* `GET /api/artists/tracks` - returns tracks from the artist
* `POST /api/artists` - creates artist

### **`annotations`** (for tracks only)
* `GET /api/tracks/:id/annotations` - returns annotations for a track
* `GET /api/users/:id/annotations` - returns annotations made by a user
* `POST /api/annotations` - creates new annotation
* `PATCH /api/annotations/:id` - edits annotation (counts as a contribution) 

### **`bios`** (for tracks, artists, albums)
* `GET /api/tracks/:id/bios` - returns bios for a track
* `GET /api/albums/:id/bios` - returns bios for an album
* `GET /api/artists/:id/bios` - returns bios for an artist
* `GET /api/users/:id/bios` - returns bios made by a user
* `POST /api/bios` - creates new bio

### **`comments`**
* `GET /api/tracks/:id/comments` - returns comments for a track
* `GET /api/users/:id/comments` - returns comments made by a user

### **`contributions`**
* `GET /api/users/:id/contributions` - returns contributions (suggestions) made by a user
  * Contributions are generally not viewable for other reasons (other than by mods), but verification of suggestions will likely not be implemented!