# `GET /restaurants`

## Description

Fetch restaurants instances

## Parameters

* **food**
  * **In**: query
  * **Type**: string
  * **Description**: Filters restaurants list by kind of food
  * **Required**: false
  * **Example**: ``` Sushi ```

* **name**
  * **In**: query
  * **Type**: string
  * **Description**: Filters restaurants list by name. The specified name will be searched inside the restaurant name
  * **Required**: false
  * **Example**: ``` Kimiama ```

## Authentication

Unnecessary

## Response content type

application/json

## Responses

**Code 200**: Success

```
[
  {
    "formatted_address": "Viale Tasso, 21/A, 47838 Riccione RN",
    "formatted_phone_number": "0541 697463",
    "geometry": {
      "location": {
        "lat": 44.005249,
        "lng": 12.653451
      },
      "viewport": {
        "northeast": {
          "lat": 44.005249,
          "lng": 12.653451
        },
        "southwest": {
          "lat": 44.005249,
          "lng": 12.653451
        }
      }
    },
    "name": "Kimiama",
    "rating": 4.5,
    "reviews": [
      {
        "author_name": "Dario Dellino",
        "author_url": "https://www.google.com/maps/contrib/107350202176589664301/reviews",
        "language": "it",
        "profile_photo_url": "https://lh5.googleusercontent.com/-Fts_BA1oJbA/AAAAAAAAAAI/AAAAAAAAAAA/ACevoQPgsx59erA9cWFxl47mpt2zT9jzhw/s128-c0x00000000-cc-rp-mo-ba4/photo.jpg",
        "rating": 5,
        "relative_time_description": "a month ago",
        "text": "Ottima pizza... Personale molto gentile... Attesa per tre posti non prenotati veramente breve.. Complimenti alla prossima!",
        "time": 1532819281
      }
    ],
    "photoUrl": "https://maps.googleapis.com/maps/api/place/photo?maxwidth=400&photoreference=CmRaAAAASbjvYRmGkcGrk6MeJS6kxP4Rf1QUQuTHia9mE3tMsKVfqLOjo6-0ChvBw3PF5SXdVjx9cvFjks2BJePHC5hS8tul-6wO_91bBvh3eheRqf4FhwjhoXPHOIUIYC4K77F2EhA6MV6Uq6LCk3W2l02llvQ4GhRVAyug3F7eU6MSSBuTzzrMzMl1sQ&key=AIzaSyBtIQBtYgekv6YnUfXFGK3La0vm6armidQ",
    "id": "-LZPS8Y6xFR6Dr-boYyk",
    "food": "Sushi"
  }
]
```

**Code 400**: Error

```
[
  {
    "success": false,
    "message": "Bad response"
  }
]
```