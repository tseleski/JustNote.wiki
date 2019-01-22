# Backend Routes

## HTML

+ `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
+ `GET /api/users` - returns the user information and notes and notebooks to display (through associations)
+ `POST /api/users` - sign up

### `session`
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

### `notes`
+ `GET /api/notes` - returns relevant notes (filtered by `data`/`params`)
+ `GET /api/notes/:note_id` - returns note
+ `POST /api/notes` - creates a note
+ `PATCH /api/notes/:note_id` - edit a note
+ `DELETE /api/notes/:note_id` - delete a note

### `notebooks`
+ `POST /api/notebooks` - create a new notebook
+ `PATCH /api/notebooks/:notebook_id` - edit the name of a notebook
+ `DELETE /api/notebooks` - delete notebook

### `tags`
+ `GET /api/tags` - return relevant tags 
+ `POST /api/tags` - create a new tag 

### `taggings`
+ `POST /api/tagging/` - create new tag association
+ `DELETE /api/tagging/:tagging_id` - delete tag association from note