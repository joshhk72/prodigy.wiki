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
* `

### **`bios`** (for tracks, artists, albums)

### **`contributions`** (just for user profiles)