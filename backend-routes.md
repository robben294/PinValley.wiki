# Backend Routes

## HTML

* `GET /StaticPagesController#root`

## API Endpoints

### `users`
* `GET /api/user/:userId` - returns the user information with Pins and Boards.
* `POST /api/users` - sign up

### `session`
* `POST /api/session` - log in 
* `DELETE /api/session` - log out

### `pins`
* `GET /api/pins` - returns relevant pins
* `GET /api/pins/:pinId` - returns pin
* `POST /api/pins` - creates a pin
* `PATCH /api/pins/:pinId` - edit a pin
* `DELETE /api/pins/:pinId` - remove a pin

### `boards`
* `GET /api/boards` - returns relevant boards
* `GET /api/boards/:boardId` - returns board
* `POST /api/boards` - creates a board
* `PATCH /api/boards/:boardId` - edit a board
* `DELETE /api/boards/:boardId` - remove a board