# Backend Routes

## HTML

+ `GET /` - `StaticPagesController#root`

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
+ `POST /api/cart` - add a game to cart
+ `DELETE /api/cart` - remove a game from cart

### `gameOwnerships`
+ `POST /api/game_purchases` - purchase a game

### `gameWishlistings`
+ `POST /api/wishlist` - wishlist a game
+ `DELETE /api/wishlist` - remove a game from wishlist

### `reviews`
+ `GET /api/reviews` - returns relevant reviews (filtered by `data`/`params`)
+ `GET /api/reviews/:id` - returns review
+ `POST /api/reviews` - creates a review
+ `PATCH /api/reviews/:id` - edit a review
+ `DELETE /api/reviews/:id` - remove a review

### `likes`
+ `POST /api/likes` - like a review
+ `DELETE /api/likes/:id` - unlike a review

Note: likes does not include a `GET` route because we will have these routes render the `api/chirps/show.json.jbuilder` view. See [Sample State](sample-state). 