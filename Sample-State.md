``` json
{
  "entities": {
    "users": {
      "1": {
        "id": 1,
        "firstName": "Brad",
        "lastName": "Mckringle",
        "email": "Irock123@gmail.com"
      },
      "2": {
        "id": 2,
        "firstName": "Jason",
        "lastName": "Zhang",
        "email": "Jzhang@gmail.com",
        "phone": "7182308921",
        "nationality": "American",
        "profilePic": "my_pic.jpg",
        "dateOfBirth": "2001-12-03",
        "age": 22
      }
    },
    "listings": {
      "1": {
        "id": 1,
        "hostId": 782,
        "propertyName": "Great Escape Hostel",
        "propertyType": "hostel",
        "address": "6720 Bay Street, San Diego, California, USA, 78179",
        "city": "San Diego",
        "rooms": [3613619,39173917,5615461],
        "country": "United States of America",
        "distanceFromCityCenter": 12.1,
        "latitude": 38.101801830,
        "longitude": -12.12121244
      },
      "2": {
        "id": 2,
        "hostId": 7979,
        "propertyName": "Mad Monkey",
        "propertyType": "hostel",
        "address": "86 Kawloon, Bangkok, Thailand, 912310",
        "city": "Bangkok",
        "country": "Thailand",
        "description": "The best hostel located in all of Thailand. Come and visit to have a great time",
        "facilities": "Pool, full kitchen, bathroom",
        "houseRules": "No peeing in pool. Clothes must be worn at all times",
        "rooms": [3613619,39173917,5615461],
        "ratingsAndReviews": [[10.0, "amazing hostel"],[7.2, "nice hostel but someone peed in the pool"]],
        "distanceFromCityCenter": 12.1,
        "latitude": 38.101801830,
        "longitude": -12.12121244,
        "hasWifi?": true,
        "hasBreakfast?": true,
      }
    },
    "rooms": {
      "1": {
        "id": 1, 
        "listingId": 1,
        "type": "private",
        "description": "private room located on the second floor, fits 3 people",
        "numBed": 2,
        "availableBeds": 2,
        "price": 22.52
      },
     "2": {
        "id": 2, 
        "listingId": 2,
        "type": "shared",
        "description": "shared room of up to 8 people. 4 bunk beds",
        "numBed": 8,
        "availableBeds": 3,
        "price": 2.91
      }
    },
    "reservations": {
      "1": {
        "id": 1, 
        "listingId": 1,
        "review": [9.1, "amazing place"],
        "guestId": 2,
        "numGuests": 2,
        "numNights": 7,
        "start_Date": "2022-12-12",
        "endDate": "2022-12-19",
        "totalPrice": 131.91
      },
      "2": {
        "id": 2, 
        "listingId": 2,
        "guestId": 1,
        "numGuests": 1,
        "numNights": 2,
        "startDate": "2023-11-12",
        "endDate": "2023-11-14",
        "totalPrice": 11.13,
      }
    },
    "reviews": {
      "1": {
        "id": 1, 
        "listingId": 1,
        "userId": 2,
        "reservationId": 1,
        "security": 5,
        "cleanliness": 5,
        "location": 3,
        "facilities": 4,
        "staff": 5,
        "valueForMoney": 5,
        "atmosphere": 5,
        "feedback": "great hostel. Enjoyed my stay",
        "aboutYou": "male",
        "ageGroup": "25-29",
        "tripType": "vacation",
        "totalScore": 9.1
      },
      "2": {
        "id": 2, 
        "listingId": 1,
        "userId": 1,
        "reservationId": 2
      }
    }
  },
  "ui": {
    "loading": true,
    "modal": false
  },
  "errors": {
    "login": ["Incorrect username/password combination"]
  },
  "session": { "currentUserId": 25 }
}
```