# Postgres Database Schema
## `users`
| Column Name | Data Type | Details |
| --- | --- | --- |
| `id` | bigint | not null, primary key |
| `first_name` | string | not null |
| `last_name` | string | not null |
| `email` | string | not null, indexed, unique |
| `phone` | string | indexed, unique |
| `password_digest` | string | not null |
| `session_token` | string | not null, indexed, unique |
| `nationality` | string |  |
| `profile_pic` | string |  |
| `date_of_birth` | date |  |
| `age` | integer |  |

* index on `email, unique: true`
* index on `phone, unique: true`
* index on `session_token, unique: true`
* `has_many :reservations`
* `has_many :reviews`

## `listings`
| Column Name | Data Type | Details |
| --- | --- | --- |
| `id` | bigint | not null, primary key |
| `property_name` | string | not null |
| `property_type`| string | not null |
| `address` | string | not null, indexed, unique |
| `city` | string | not null |
| `country` | string | not null |
| `check_in` | string | not null |
| `check_out` | string | not null |
| `description` | text | |
| `facilities` | text | |
| `house_rules` | text | |
| `latitude` | float | not null |
| `longitude` | float | not null |
| `has_wifi?` | boolean | |
| `has_breakfast?` | boolean | |

* index on `address, unique: true`
* `has_many :reservations`
* `has_many :reviews`
* `has_many :rooms`

## `rooms`
| Column Name | Data Type | Details |
| --- | --- | --- |
| `id` | bigint | not null, primary key |
| `listing_id` | bigint | not null, indexed, foreign key |
| `type` | string | not null |
| `description` | text | |
| `num_bed` | integer | not null |
| `available_beds` | integer | not null |
| `price` | float | not null |

* `listing_id` references `listings`
* index on `listing_id`
* `belongs_to :listing`

## `reviews`
| Column Name | Data Type | Details |
| --- | --- | --- |
| `id` | bigint | not null, primary key |
| `listing_id` | bigint | not null, indexed, foreign key|
| `user_id` | bigint | not null, indexed, foreign key |
| `reservation_id` | bigint | not null, indexed, foreign key |
| `security` | integer | not null |
| `cleanliness` | integer | not null |
| `location` | integer | not null |
| `facilities` | integer | not null |
| `staff` | integer | not null |
| `value_for_money` | integer | not null |
| `atmosphere` | integer | not null |
| `feedback` | text | |
| `about_you` | string | not null |
| `age_group` | string | not null |
| `trip_type` | string | not null |
| `total_score` | float | not null |

* `listing_id` references `listings`
* index on `listing_id`
* `reservation_id` references `reservations`
* index on `reference_id`
* `user_id` references `users`
* index on `user_id`
* `belongs_to :user`
* `belongs_to :listing`
* `belongs_to :reservation`

## `reservations`
| Column Name | Data Type | Details |
| --- | --- | --- |
| `id` | bigint | not null, primary key |
| `listing_id` | bigint | not null, indexed, foreign key|
| `user_id` | bigint | not null, indexed, foreign key |
| `room_id` | bigint | not null, indexed, foreign key |
| `num_guests` | integer | not null |
| `num_nights` | integer | not null |
| `start_date` | date | not null |
| `end_date` | date | not null |
| `total_price` | bigint | not null |

* `listing_id` references `listings`
* index on `listing_id`
* `index` on `user_id`
* `index` on `room_id`
* `belongs_to :listing`
* `belongs_to :user`
* `belongs_to :room`
* `has_one :review`