``` json
{
  "entities": {
    "users": {
      "1": {
        "id": 1,
        "first_name": "Brad",
        "last_name": "Mckringle",
        "email": "Irock123@gmail.com",
        "password_digest": "123456789",
        "session_token": "123gv7trfcvrdy"
      },
      "2": {
        "id": 2,
        "first_name": "Jason",
        "last_name": "Zhang",
        "email": "Jzhang@gmail.com",
        "password_digest": "123456789",
        "session_token": "123gv7trfcvrdwwwy",
        "phone": "7182308921",
        "nationality": "American",
        "profile_pic": "my_pic.jpg",
        "countries_visited": ["Greece", "Japan", "South Africa"],
        "properties_visited": [192, 35124, 10823, 5820],
        "date_of_birth": "2001-12-03",
        "age": 22,
        "upcoming_trips": [67846127489, 728594721547, 8103800183],
        "previous_trips": [897391379173197]
      }
    },
    "listings": {
      "1": {
        "id": 1,
        "host_id": 782,
        "property_name": "Great Escape Hostel",
        "property_type": "hostel",
        "address": "6720 Bay Street, San Diego, California, USA, 78179",
        "city": "San Diego",
        "country": "United States of America",
        "rooms": [3613619,39173917,5615461],
        "price": 78.12,
        "distance_from_city_center": 12.1,
        "latitude": 38.101801830,
        "longitude": -12.12121244
      },
      "2": {
        "id": 2,
        "host_id": 7979,
        "property_name": "Mad Monkey",
        "property_type": "hostel",
        "address": "86 Kawloon, Bangkok, Thailand, 912310",
        "city": "Bangkok",
        "country": "Thailand",
        "description": "The best hostel located in all of Thailand. Come and visit to have a great time",
        "facilities": "Pool, full kitchen, bathroom",
        "house_rules": "No peeing in pool. Clothes must be worn at all times",
        "rooms": [3613619,39173917,5615461],
        "price": 78.12,
        "ratings_and_reviews": [[10.0, "amazing hostel"],[7.2, "nice hostel but someone peed in the pool"]],
        "distance_from_city_center": 12.1,
        "latitude": 38.101801830,
        "longitude": -12.12121244,
        "has_wifi?": true,
        "has_breakfast?": true,
      }
    },
    "rooms": {
      "1": {
        "id": 1, 
        "listing_id": 1,
        "type": "private",
        "description": "private room located on the second floor, fits 3 people",
        "num_bed": 2,
        "available_beds": 2,
        "price": 22.52
      },
     "2": {
        "id": 2, 
        "listing_id": 2,
        "type": "shared",
        "description": "shared room of up to 8 people. 4 bunk beds",
        "num_bed": 8,
        "available_beds": 3,
        "price": 2.91
      }
    },
    "reservations": {
      "1": {
        "id": 1, 
        "listing_id": 1,
        "review": [9.1, "amazing place"],
        "guest_id": 2,
        "num_guests": 2,
        "num_nights": 7,
        "start_date": "2022-12-12",
        "end_date": "2022-12-19",
        "total_price": 131.91
      },
      "2": {
        "id": 2, 
        "listing_id": 2,
        "guest_id": 1,
        "num_guests": 1,
        "num_nights": 2,
        "start_date": "2023-11-12",
        "end_date": "2023-11-14",
        "total_price": 11.13,
      }
    },
    "reviews": {
      "1": {
        "id": 1, 
        "listing_id": 1,
        "user_id": 2,
        "reservation_id": 1,
        "security": 5,
        "cleanliness": 5,
        "location": 3,
        "facilities": 4,
        "staff": 5,
        "value_for_money": 5,
        "atmosphere": 5,
        "feedback": "great hostel. Enjoyed my stay",
        "about_you": "male",
        "age_group": "25-29",
        "trip_type": "vacation",
        "total_score": 9.1
      },
      "2": {
        "id": 2, 
        "listing_id": 1,
        "user_id": 1,
        "reservation_id": 2
      }
    }
  },
  "ui": {
    "loading": true,
    "modal": false
  },
  "errors": {
    "login": ["Incorrect username/password combination"],
    "chirpForm": ["Chirp body cannot be blank"]
  },
  "session": { "currentUserId": 25 }
}
```