# `POST /updateRestaurant/:restaurantId`

## Description

Update existing restaurant instance

## Parameters

* **restaurantId**
  * **In**: path
  * **Type**: string
  * **Description**: Restaurant firebase id
  * **Required**: true
  * **Example**: ``` -Lf08RT9xUfEWLF9Z7IU ```

* **restaurant**
  * **In**: body
  * **Type**: object
  * **Description**: Restaurant object
  * **Required**: true
  * **Example**: ``` { "name": "Kimiama", "city": "Riccione", "food": "Sushi" } ```

## Authentication

* **Authorization**
  * **type**: APIKeyHeader (apiKey)

## Response content type

application/json

## Responses

**Code 200**: Success

```
[
  {
    "success": true,
    "message": "Operation complete succesfully"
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

**Code 401**: Unauthorized

```
"Unauthorized"
```