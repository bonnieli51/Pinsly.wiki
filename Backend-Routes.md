## HTML 

`GET /` = `StaticPagesController#root`

## API Endpoints

### `users`

+ `GET /api/users` - returns user information 

+ `POSTS /api/users` - sign up 

### `session`

+ `POST /api/session`- log in
+ `DELETE /api/session` - log out

### `pins`

+ `GET /api/pins/:id` - returns a pin
+ `POST /api/pins` - creates a pin
+ `PATCH /api/pins/:id` - edits a pin 
+ `DELETE /api/pins/:id` - deletes a pin

### `boards` 
+ `GET /api/boards/:id` -returns a board
+ `POST api/boards` - creates a board
+ `PATCH /api/boards/:id` - edit a board
+ `DELETE /api/boards/:id` - delete a board

### `comments`
+ `POST api/comments` - creates a comment
+ `PATCH /api/comments/:id` - edit a comment
+ `DELETE /api/comments/:id` - delete a comment
