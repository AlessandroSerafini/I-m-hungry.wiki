# `GET /restaurants/:restaurantId`

## Description

Fetch restaurant details instance stored in Firebase realtime database

## Parameters

* **restaurantId**
  * **In**: path
  * **Type**: string
  * **Description**: Restaurant firebase id
  * **Required**: true
  * **Example**: ``` -Lf08RT9xUfEWLF9Z7IU ```

## Authentication

Unnecessary

## Response content type

application/json

## Responses

**Code 200**: Success

```
{
  "id": "-LZPS8Y6xFR6Dr-boYyk",
  "city": "Riccione",
  "food": "Sushi",
  "name": "Kimiama"
}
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

**Code 503**: Error

```
"Bad response"
```