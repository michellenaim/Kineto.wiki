# Backend Routes

## HTML

+ `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
+ `POST /api/users` - sign up

### `session`
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

### `chirps`
+ `GET /api/list` - returns relevant chirps (filtered by `data`/`params`)
+ `GET /api/list/:id` - returns chirp
+ `POST /api/list` - creates a chirp
+ `PATCH /api/list/:id` - edit a chirp
+ `DELETE /api/list/:id` - remove a chirp

### `likes`
+ `POST /api/chirps/:chirp_id/likes` - like a chirp
+ `DELETE /api/chirps/:chirp_id/likes` - unlike a chirp

Note: likes does not include a `GET` route because we will have these routes render the `api/chirps/show.json.jbuilder` view. See [Sample State](sample-state).