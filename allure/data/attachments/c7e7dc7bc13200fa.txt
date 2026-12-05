# API transcript

## 1. POST https://restful-booker.herokuapp.com/booking → 200 (250 ms)

Target `restful-booker`, correlation ID `bde09fea-8ec7-4b4b-8af2-013f32bc91df`, at 2026-12-05T12:24:09.998778+00:00

Request body:

```json
{
  "firstname": "qa-keep-2ea06d05",
  "lastname": "Lovelace",
  "totalprice": 240,
  "depositpaid": true,
  "bookingdates": {
    "checkin": "2026-12-19",
    "checkout": "2026-12-22"
  },
  "additionalneeds": "Breakfast"
}
```

Response body:

```json
{
  "bookingid": 4793,
  "booking": {
    "firstname": "qa-keep-2ea06d05",
    "lastname": "Lovelace",
    "totalprice": 240,
    "depositpaid": true,
    "bookingdates": {
      "checkin": "2026-12-19",
      "checkout": "2026-12-22"
    },
    "additionalneeds": "Breakfast"
  }
}
```

## 2. PUT https://restful-booker.herokuapp.com/booking/4793 → 403 (81 ms)

Target `restful-booker`, correlation ID `ce5706f3-6f34-4e71-ab4e-57f391ae25bb`, at 2026-12-05T12:24:10.249718+00:00

Request body:

```json
{
  "firstname": "qa-changed-16709113",
  "lastname": "Lovelace",
  "totalprice": 240,
  "depositpaid": true,
  "bookingdates": {
    "checkin": "2026-12-19",
    "checkout": "2026-12-22"
  },
  "additionalneeds": "Breakfast"
}
```

Response body:

```text
Forbidden
```

## 3. GET https://restful-booker.herokuapp.com/booking/4793 → 200 (81 ms)

Target `restful-booker`, correlation ID `b096af35-628b-4103-ade7-18a88099c639`, at 2026-12-05T12:24:10.331033+00:00

Response body:

```json
{
  "firstname": "qa-keep-2ea06d05",
  "lastname": "Lovelace",
  "totalprice": 240,
  "depositpaid": true,
  "bookingdates": {
    "checkin": "2026-12-19",
    "checkout": "2026-12-22"
  },
  "additionalneeds": "Breakfast"
}
```

## 4. GET https://restful-booker.herokuapp.com/booking/4793 → 200 (81 ms)

Target `restful-booker`, correlation ID `10e500a7-3fa7-4bf5-b27b-e0e3f8665db0`, at 2026-12-05T12:24:10.413239+00:00

Response body:

```json
{
  "firstname": "qa-keep-2ea06d05",
  "lastname": "Lovelace",
  "totalprice": 240,
  "depositpaid": true,
  "bookingdates": {
    "checkin": "2026-12-19",
    "checkout": "2026-12-22"
  },
  "additionalneeds": "Breakfast"
}
```

## 5. DELETE https://restful-booker.herokuapp.com/booking/4793 → 201 (81 ms)

Target `restful-booker`, correlation ID `5a42628b-c2a7-429b-b6a3-7a19d1474cba`, at 2026-12-05T12:24:10.494518+00:00

Response body:

```text
Created
```

## 6. GET https://restful-booker.herokuapp.com/booking/4793 → 404 (81 ms)

Target `restful-booker`, correlation ID `3f65e686-f221-4e2e-be5e-b540c36a0ca7`, at 2026-12-05T12:24:10.575500+00:00

Response body:

```text
Not Found
```

