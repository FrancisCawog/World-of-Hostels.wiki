# Postgres Database Schema
## users
| Column Name | Data Type | Details |
| --- | --- | --- |
| id | bigint | not null, primary key |
| first_name | string | not null |
| last_name | string | not null |
| email | string | not null, unique |
| password_digest | string | not null |
| session_token | string | not null, indexed, unique |
| nationality | string |  |
| profile_pic | string |  |
| countries_visited | string |  |
| properties_visited | string |  |
| date_of_birth | date |  |
| age | integer |  |
| upcoming_trips | string |  |
| previous_trips | string |  |
## listings

## rooms

## reviews

## reservations