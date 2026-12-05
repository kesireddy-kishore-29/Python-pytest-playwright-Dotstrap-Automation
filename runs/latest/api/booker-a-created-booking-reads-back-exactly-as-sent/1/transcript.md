# API transcript

## 1. POST https://restful-booker.herokuapp.com/booking → 200 (246 ms)

Target `restful-booker`, correlation ID `2a6bc189-6603-44e1-9fda-16c47e8f4a85`, at 2026-12-05T12:24:09.426867+00:00

Request body:

```json
{
  "firstname": "qa-guest-f816f8e5",
  "lastname": "Lovelace",
  "totalprice": 240,
  "depositpaid": true,
  "bookingdates": {
    "checkin": "2026-12-19",
    "checkout": "2026-12-22"
  },
  "additionalneeds": "Late check-in"
}
```

Response body:

```json
{
  "bookingid": 4737,
  "booking": {
    "firstname": "qa-guest-f816f8e5",
    "lastname": "Lovelace",
    "totalprice": 240,
    "depositpaid": true,
    "bookingdates": {
      "checkin": "2026-12-19",
      "checkout": "2026-12-22"
    },
    "additionalneeds": "Late check-in"
  }
}
```

## 2. GET https://restful-booker.herokuapp.com/booking/4737 → 200 (80 ms)

Target `restful-booker`, correlation ID `d6bc926c-c300-479b-9ee0-55989e0fe4d7`, at 2026-12-05T12:24:09.672942+00:00

Response body:

```json
{
  "firstname": "qa-guest-f816f8e5",
  "lastname": "Lovelace",
  "totalprice": 240,
  "depositpaid": true,
  "bookingdates": {
    "checkin": "2026-12-19",
    "checkout": "2026-12-22"
  },
  "additionalneeds": "Late check-in"
}
```

## 3. GET https://restful-booker.herokuapp.com/booking/4737 → 200 (80 ms)

Target `restful-booker`, correlation ID `77e2a584-f189-4eb6-9f81-23f9c4b4ff0b`, at 2026-12-05T12:24:09.753592+00:00

Response body:

```json
{
  "firstname": "qa-guest-f816f8e5",
  "lastname": "Lovelace",
  "totalprice": 240,
  "depositpaid": true,
  "bookingdates": {
    "checkin": "2026-12-19",
    "checkout": "2026-12-22"
  },
  "additionalneeds": "Late check-in"
}
```

## 4. DELETE https://restful-booker.herokuapp.com/booking/4737 → 201 (80 ms)

Target `restful-booker`, correlation ID `811080b7-9230-4666-97c2-d8ef17d9e130`, at 2026-12-05T12:24:09.833497+00:00

Response body:

```text
Created
```

## 5. GET https://restful-booker.herokuapp.com/booking/4737 → 404 (80 ms)

Target `restful-booker`, correlation ID `ce91f256-aa06-4565-b94c-45cc764b8b77`, at 2026-12-05T12:24:09.913112+00:00

Response body:

```text
Not Found
```

