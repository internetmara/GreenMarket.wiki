## HTML
* `GET /` `StaticPagesController#root`

## API Endpoints

### `users`
* `POST /api/users` - signs up a new user/ returns information
* `GET /api/user/:id` - returns the user's information 
* `PATCH /api/users/:id` - edits a user's information

### `session`
* `POST /api/session` - logging in user, returns the current user 
* `DELETE /api/session` - signing out a user

### `items`
* `GET /api/items` - shows all items
* `GET /api/item/:id` - return a specific item 
* `POST /api/item` - adding items