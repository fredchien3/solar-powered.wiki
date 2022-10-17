# Backend Routes

## API Endpoints

### `users`
+ `GET /api/users` - User Search feature
+ `GET /api/users/:id` - user profile view
+ `POST /api/users` - sign up

### `session`
+ `POST /api/session` - log in
+ `DELETE /api/session` - log out

### `games`
+ `GET /api/games` - returns relevant games (filtered by `data`/`params`)
+ `GET /api/games/:id` - returns game

### `cartItems`
+ `POST /api/cartItems/:id` (gameId) - add a game to the cart of the current user
+ `GET /api/cartItems` - view the cart of the current user
+ `DELETE /api/cartItems/:id` (gameId) - remove a game from cart of the current user

### `libraryItems`
+ `POST /api/libraryItems` (gameId) - add a game to the library of the current user
+ `GET /api/libraryItems/:user_id` - fetch a user's owned games

### `wishlistItems`
+ `POST /api/wishlist` - wishlist a game
+ `DELETE /api/wishlist` - remove a game from wishlist

### `reviews`
+ `GET /api/reviews` - returns relevant reviews (filtered by `data`/`params`)
+ `POST /api/reviews` - creates a review
+ `PATCH /api/reviews/:id` - edit a review
+ `DELETE /api/reviews/:id` - remove a review

### `likes`
+ `POST /api/likes` - like a review
+ `DELETE /api/likes/:id` - unlike a review