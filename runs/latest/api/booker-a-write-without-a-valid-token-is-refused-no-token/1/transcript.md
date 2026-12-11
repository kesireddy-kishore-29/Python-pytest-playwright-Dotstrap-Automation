# API transcript

## 1. POST https://restful-booker.herokuapp.com/booking → 200 (280 ms)

Target `restful-booker`, correlation ID `22803e0f-75c4-4394-aa9b-d0844a5f90ab`, at 2026-12-11T19:57:01.662073+00:00

Request body:

```json
{
  "firstname": "qa-keep-24841f8c",
  "lastname": "Lovelace",
  "totalprice": 240,
  "depositpaid": true,
  "bookingdates": {
    "checkin": "2026-12-25",
    "checkout": "2026-12-28"
  },
  "additionalneeds": "Breakfast"
}
```

Response body:

```json
{
  "bookingid": 3389,
  "booking": {
    "firstname": "qa-keep-24841f8c",
    "lastname": "Lovelace",
    "totalprice": 240,
    "depositpaid": true,
    "bookingdates": {
      "checkin": "2026-12-25",
      "checkout": "2026-12-28"
    },
    "additionalneeds": "Breakfast"
  }
}
```

## 2. PUT https://restful-booker.herokuapp.com/booking/3389 → 403 (84 ms)

Target `restful-booker`, correlation ID `feb4a34a-a3bc-47fa-9992-a547888b8a5a`, at 2026-12-11T19:57:01.943243+00:00

Request body:

```json
{
  "firstname": "qa-changed-51807f4f",
  "lastname": "Lovelace",
  "totalprice": 240,
  "depositpaid": true,
  "bookingdates": {
    "checkin": "2026-12-25",
    "checkout": "2026-12-28"
  },
  "additionalneeds": "Breakfast"
}
```

Response body:

```text
Forbidden
```

## 3. GET https://restful-booker.herokuapp.com/booking/3389 → 200 (84 ms)

Target `restful-booker`, correlation ID `ddbbbce6-03ba-4d58-9c7c-b88b15232c9f`, at 2026-12-11T19:57:02.027234+00:00

Response body:

```json
{
  "firstname": "qa-keep-24841f8c",
  "lastname": "Lovelace",
  "totalprice": 240,
  "depositpaid": true,
  "bookingdates": {
    "checkin": "2026-12-25",
    "checkout": "2026-12-28"
  },
  "additionalneeds": "Breakfast"
}
```

## 4. GET https://restful-booker.herokuapp.com/booking/3389 → 200 (84 ms)

Target `restful-booker`, correlation ID `15445b67-89a7-4399-9ff2-aed79b4543e3`, at 2026-12-11T19:57:02.112606+00:00

Response body:

```json
{
  "firstname": "qa-keep-24841f8c",
  "lastname": "Lovelace",
  "totalprice": 240,
  "depositpaid": true,
  "bookingdates": {
    "checkin": "2026-12-25",
    "checkout": "2026-12-28"
  },
  "additionalneeds": "Breakfast"
}
```

## 5. DELETE https://restful-booker.herokuapp.com/booking/3389 → 201 (84 ms)

Target `restful-booker`, correlation ID `839ed0af-3cc8-4d4c-8c55-5c0b6c798e74`, at 2026-12-11T19:57:02.196898+00:00

Response body:

```text
Created
```

## 6. GET https://restful-booker.herokuapp.com/booking/3389 → 404 (84 ms)

Target `restful-booker`, correlation ID `550675ac-15b2-45e7-9b48-1afd17de935e`, at 2026-12-11T19:57:02.281179+00:00

Response body:

```text
Not Found
```

