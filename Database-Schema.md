# Postgres Database Schema
## users
| Column Name | Data Type | Details |
| --- | --- | --- |
| id | bigint | not null, primary key |
| first_name | string | not null |
| last_name | string | not null |
| email | string | not null, unique |
| phone | bigint | unique |
| password_digest | string | not null |
| session_token | string | not null, indexed, unique |
| nationality | string |  |
| profile_pic | string |  |
| countries_visited | array |  |
| properties_visited | array |  |
| date_of_birth | date |  |
| age | integer |  |
| upcoming_trips | array |  |
| previous_trips | array |  |
## listings
| Column Name | Data Type | Details |
| --- | --- | --- |
| id | bigint | not null, primary key |
| host_id | bigint | not null, indexed, foreign key |
| property_name | string | not null |
| property_type| string | not null |
| address | string | not null, unique |
| city | string | not null |
| country | string | not null |
| description | text | |
| facilities | text | |
| house_rules | text | |
| rooms | array | not null |
| price | integer | not null |
| ratings_and_reviews | array | |
| distance_from_city_center | bigint | not null |
| latitude | float | not null |
| longitude | float | not null |
| has_wifi? | boolean | |
| has_breakfast? | boolean | |

## rooms
| Column Name | Data Type | Details |
| --- | --- | --- |
| id | bigint | not null, primary key |
| listing_id | bigint | not null, indexed, foreign key |
| type | string | not null |
| description | text | |
| bed_type | string | not null |
| num_bed | integer | not null |
| available_beds | integer | not null |
| price | bigint | not null |

## reviews
| Column Name | Data Type | Details |
| --- | --- | --- |
| id | bigint | not null, primary key |
| listing_id | bigint | not null, indexed, foreign key|
| user_id | bigint | not null, indexed, foreign key |
| reservation_id | bigint | not null, indexed, foreign key |
| security | integer | |
| cleanliness | integer | |
| location | integer | |
| facilities | integer | |
| staff | integer | |
| value_for_money |  integer | |
| atmosphere | integer | |
| feedback | text | |
| about_you | string | |
| age_group | string | |
| trip_type | string | |
| total_score | integer | |

## reservations
| Column Name | Data Type | Details |
| --- | --- | --- |
| id | bigint | not null, primary key |
| listing_id | bigint | not null, indexed, foreign key|
| user_id | bigint | not null, indexed, foreign key 
| review| array |  |
| guest_id | bigint | not null, indexed, foreign key |
| num_guests | integer | not null |
| num_nights | integer | not null |
| start_date | date | not null |
| end_date | date | not null |
| total_price | bigint | not null |
