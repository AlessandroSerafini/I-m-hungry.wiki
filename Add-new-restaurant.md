# `PUT /addRestaurant`

## Description

Create new restaurant instance

## Parameters

* **restaurantId**
  * **In**: path
  * **Type**: string
  * **Description**: Restaurant firebase id
  * **Required**: true

## Authentication

* **Authorization**
  * **type**: APIKeyHeader (apiKey)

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