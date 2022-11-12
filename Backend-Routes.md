# Backend Routes

## API Endpoints

### `session`
+ `GET /api/session` - fetch currently logged in user
+ `DELETE /api/session` - log out
+ `POST /api/session` - log in

### `users`
+ `POST /api/users` - sign up
+ `GET /api/users/:id` - fetch user
+ `GET /api/users` - User Search feature (not yet implemented)

### `games`
+ `GET /api/games` - returns relevant games
+ `GET /api/games/:id` - fetch single game, all related reviews, and all related review votes

### `cartItems`
+ `GET /api/cartItems` - view the cart of the current user
+ `POST /api/cartItems` - add a game to the cart of the current user
+ `DELETE /api/cartItems/:id` - remove a game from cart of the current user

### `libraryItems`
+ `GET /api/libraryItems/?user_id=` (userId) - fetch a user's owned games
+ `POST /api/libraryItems` (libraryItem) - add a game to the library of the current user

### `wishlistItems`
+ `GET /api/wishlist/?user_id=` (userId) - view a user's wishlist
+ `POST /api/wishlist` - wishlist a game
+ `DELETE /api/wishlist` - remove a game from wishlist

### `reviews`
+ `GET /api/games/:game_id/reviews` - fetch a game's reviews
+ `POST /api/games/:game_id/reviews` - post a new review on a game
+ `PATCH /api/reviews/:id` - edit review
+ `DELETE /api/reviews/:id` - remove review

### `review_votes`
+ `POST /api/reviews/:review_id/review_votes` - vote on a review
+ `PATCH /api/review_votes/:id` - update a review's value ("yes", "no", "funny")
+ `DELETE /api/review_votes/:id` - remove vote from review