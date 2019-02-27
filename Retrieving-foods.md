# `GET /foods`

## Description

Fetch foods instances

## Parameters

No parameters

## Authentication

Unnecessary

## Response content type

application/json

## Responses

**Code 200**: Success

```
[
  {
    "name": "Sushi"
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