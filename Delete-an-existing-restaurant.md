# `DELETE /deleteRestaurant/:restaurantId`

## Description

Delete a restaurant instance

## Parameters

* **restaurantId**
  * **In**: path
  * **Type**: string
  * **Description**: Restaurant firebase id
  * **Required**: true
  * **Example**: ``` -Lf08RT9xUfEWLF9Z7IU ```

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