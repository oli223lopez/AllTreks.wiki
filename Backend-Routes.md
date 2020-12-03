## HTML
* `GET / StaticPagesController#root`

## API Endpoints
### `users`
* `GET /api/users` - returns the user profile page
* `PATCH /api/users/:id` - edit users profile page 
* `POST /api/users` - sign up

### `sessions`
* `POST /api/session` - log in
* `DELETE /api/session - log out

### `hikes`
* `GET /api/hikes` -returns the user a list of all hikes
* `GET /api/hikes/:id` - returns the user a specified hike

### `national_parks`
* `GET /api/national_parks/:id' - returns the specified national park

### `photos`
* `GET /api/users/:users_id/photos` - returns photos
* `POST /api/photos` - create photos
* `DELETE /api/photos/:id` - delete photos

### `reviews`
* `GET /api/users/:userId/reviews` - return reviews
* `POST /api/reviews` - create review
* `PATCH /api/reviews/:id` - edit existing review
* `DELETE /api/reviews/:id` - delete existing review



