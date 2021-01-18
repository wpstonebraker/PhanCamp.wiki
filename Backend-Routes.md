# Backend Routes

## HTML

***

* `GET /` `StaticPagesController#root`

## API Endpoints

***

### `users`
* `GET /api/users` - return all artists for search function
* `GET /api/users/:id` - return a specific artist or users page
* `POST /api/users` - sign up
### `session`
* `POST /api/session` - log in
* `DELETE /api/session` - log out
### `albums`
* `GET /api/albums` - return a list of all albums for search feature
* `GET /api/albums/:id` - return the complete load of information for a single album
* `POST /api/albums` - create an album
* `PATCH /api/albums/:id` - edit an albums information
* `DELETE /api/albums/:id` - remove an album from the website
* `GET /api/users/:user_id/albums` - return all albums associated with the artist
### `tracks`
* `GET /api/tracks` - return a list of all tracks for search feature
* `GET /api/track/:id` - return the complete load of information for a single track
* `POST /api/tracks` - create a single track
* `PATCH /api/tracks/:id` - edit the information for a single track
* `DELETE /api/tracks/:id` - remove a track from the website
* `GET /api/users/:user_id/tracks` - return all tracks associated with the artist