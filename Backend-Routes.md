# HTML

* `GET /` - `StaticPagesController#FrontendIndex`

## `users`

* `GET /api/users/:id` - returns a user's information
* `PATCH /api/users/:id` - updates a user's information
* `POST /api/users` - creating a new user

## `listings`

* `GET /api/listings` - returns all listings
* `GET /api/listings/:id` - returns a specific listing

## `reservations`

* `POST /api/listings/:listings_id/reservations` - creates a reservation
* `GET /api/user/:user_id/reservations` - return all reservations for the logged in user
* `PUT /api/reservations/:id` - edits a reservation(dates/guests)
* `DELETE /api/reservations/:id` - cancels a reservation
* `GET /api/listings/:listing_id/reservations` - return all reservations for a certain listing

## `reviews`

* `GET /api/listings/:listing_id/reviews` - lists all the reviews for a certain listing
* `PUT /api/listings/:listing_id/reviews` - creates a new review for a certain listing
* `GET /api/users/:user_id/reviews` - lists all the reviews the logged in user created
* `GET /api/users/:user_id/reviews/:listing_id` - lists a specific review the logged in user created

## `rooms`

* `GET /api/listings/:listing_id/rooms` - lists all the rooms for a specific listing
* `PATCH /api/listings/listing_id/rooms/:room_id` - updates the specific room for a specific listing

## `session`

* `POST /api/session` - login
* `DELETE /api/session` - logout