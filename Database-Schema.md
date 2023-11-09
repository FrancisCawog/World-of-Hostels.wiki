# Postgres Database Schema
## users
| Column Name | Data Type | Details |
| --- | --- | --- |
| `id` | bigint | not null, primary key |
| `first_name` | string | not null |
| `last_name` | string | not null |
| `email` | string | not null, indexed, unique |
| `phone` | bigint | indexed, unique |
| `password_digest` | string | not null |
| `session_token` | string | not null, indexed, unique |
| `nationality` | string |  |
| `profile_pic` | string |  |
| `date_of_birth` | date |  |
| `age` | integer |  |

* index on `email, unique: true`
* index on `phone, unique: true`
* index on `session_token, unique: true`
* `has_many :listings`
* `has_many :reservations`
* `has_many :reviews`
* `has_many` previous_trips through `:reservations`
* `has_many` upcoming_trips through `:reservations`
* `has_many` countries_visited through `:reservations`
* `has_many` properties_visited through `:reservations`

## listings
| Column Name | Data Type | Details |
| --- | --- | --- |
| `id` | bigint | not null, primary key |
| `host_id` | bigint | not null, indexed, foreign key |
| `property_name` | string | not null |
| `property_type`| string | not null |
| `address` | string | not null, indexed, unique |
| `city` | string | not null |
| `country` | string | not null |
| `description` | text | |
| `facilities` | text | |
| `house_rules` | text | |
| `rooms` | array | not null |
| `price` | integer | not null |
| `ratings_and_reviews` | array | |
| `distance_from_city_center` | bigint | not null |
| `latitude` | float | not null |
| `longitude` | float | not null |
| `has_wifi?` | boolean | |
| `has_breakfast?` | boolean | |

* `host_id` references `users`
* index on `host_id`
* index on `address, unique: true`
* `has_many :reservations`
* `has_many :reviews`
* `has_many :rooms`
* `belongs_to :owner`

## rooms
| Column Name | Data Type | Details |
| --- | --- | --- |
| `id` | bigint | not null, primary key |
| `listing_id` | bigint | not null, indexed, foreign key |
| `type` | string | not null |
| `description` | text | |
| `num_bed` | integer | not null |
| `available_beds` | integer | not null |
| `price` | bigint | not null |

* `listing_id` references `listings`
* index on `listing_id`
* `belongs_to :listing`

## reviews
| Column Name | Data Type | Details |
| --- | --- | --- |
| `id` | bigint | not null, primary key |
| `listing_id` | bigint | not null, indexed, foreign key|
| `user_id` | bigint | not null, indexed, foreign key |
| `reservation_id` | bigint | not null, indexed, foreign key |
| `security` | integer | |
| `cleanliness` | integer | |
| `location` | integer | |
| `facilities` | integer | |
| `staff` | integer | |
| `value_for_money` |  integer | |
| `atmosphere` | integer | |
| `feedback` | text | |
| `about_you` | string | |
| `age_group` | string | |
| `trip_type` | string | |
| `total_score` | integer | |

* `listing_id` references `listings`
* index on `listing_id`
* `reservation_id` references `reservations`
* index on `reference_id`
* `user_id` references `users`
* index on `user_id`
* `belongs_to :user`
* `belongs_to :listing`
* `belongs_to :reservation`

## reservations
| Column Name | Data Type | Details |
| --- | --- | --- |
| `id` | bigint | not null, primary key |
| `listing_id` | bigint | not null, indexed, foreign key|
| `review` | array |  |
| `guest_id` | bigint | not null, indexed, foreign key |
| `num_guests` | integer | not null |
| `num_nights` | integer | not null |
| `start_date` | date | not null |
| `end_date` | date | not null |
| `total_price` | bigint | not null |

* `listing_id` references `listings`
* index on `listing_id`
* `guest_id` references `users`
* `index` on `guest_id`
* `belongs_to :listing`
* `belongs_to :user`
* `has_one :review`