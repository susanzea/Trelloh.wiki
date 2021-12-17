# Backend Routes


- `GET /` `StaticPagesController#root`

## API Endpoints

#THINGS I'LL NEED FROM BACKEND DB
### users
- `POST /api/users` - sign up a new user, returns current user information (the new user)
- `PATCH /api/users/:id` - edit a user (only when id is current user)
- `GET /api/boards/:id/users` returns users that are shared on a board
- `GET /api/users/:id` - returns details of a single user, their boards

### boards
- `GET /api/boards/:id/` returns a user's board
- `POST /api/boards` creates a new board
- `DELETE /api/boards/:id` removes a board
- `PATCH /api/boards/:id` edits a board

###lists
- `GET /api/lists/:id` returns a specific list
- `POST /api/lists` creates a list
- `DELETE /api/lists` removes a list

### cards
- `POST /api/cards` creates a card
- `DELETE /api/cards/:id` creates a card
- `PATCH /api/cards/:id` edit a card

### comments
- `POST /api/comment` creates a comment
- `DELETE /api/comment/:id` creates a comment
- `PATCH /api/comments/:id` edit a comment

### `session`
- `POST /api/session` - log in - returns current user information
- `DELETE api/session` - log out

