# `GET /login`

## Description

Return the secret cookie value. You have to pass it in [add](https://github.com/AlessandroSerafini/I-m-hungry/wiki/Add-new-restaurant), [update](https://github.com/AlessandroSerafini/I-m-hungry/wiki/Update-existing-restaurant) and [delete](https://github.com/AlessandroSerafini/I-m-hungry/wiki/Delete-an-existing-restaurant) paths.

## Parameters

* **username**
  * **In**: query
  * **Type**: string
  * **Description**: Username
  * **Required**: true
  * **Example**: ``` mario.rossi ```

* **password**
  * **In**: query
  * **Type**: string
  * **Description**: Password
  * **Required**: true
  * **Example**: ``` secretpassword ```

## Authentication

Unnecessary

## Response content type

application/json

## Responses

**Code 200**: Success

```
{
  "success": true,
  "message": "abcde12345"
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