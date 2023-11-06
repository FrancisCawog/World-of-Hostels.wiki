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
      "11": {
        "id": 11,
        "username": "blue_macaw",
        "imgUrl": null       
      },
      "25": {
        "id": 25,
        "username": "blue_toucan",
        "imgUrl": "https://cdn.pixabay.com/photo/2015/10/01/16/43/toucan-967334_960_720.jpg"
      }
    },
    "likes": {
      "1": {
        "id": 1, 
        "userId": 2,
        "chirpId": 1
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