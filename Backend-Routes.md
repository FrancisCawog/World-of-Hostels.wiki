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
* `GET /api/listings/:listings_id/reservations` - return all reservations for a certain listing

## `reviews`

## `rooms`

## `session`