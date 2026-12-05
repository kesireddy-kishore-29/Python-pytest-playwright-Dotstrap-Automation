# API transcript

## 1. POST https://restful-booker.herokuapp.com/booking → 200 (204 ms)

Target `restful-booker`, correlation ID `06ee5873-0fda-45c4-9143-01aa487d8398`, at 2026-12-05T12:24:09.452249+00:00

Request body:

```json
{
  "firstname": "qa-keep-e4f52f9b",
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
  "bookingid": 4735,
  "booking": {
    "firstname": "qa-keep-e4f52f9b",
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

## 2. PUT https://restful-booker.herokuapp.com/booking/4735 → 403 (67 ms)

Target `restful-booker`, correlation ID `3a0692a9-791a-45ee-9f70-6b852cbfb325`, at 2026-12-05T12:24:09.656836+00:00

Request body:

```json
{
  "firstname": "qa-changed-b242aaf3",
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

## 3. GET https://restful-booker.herokuapp.com/booking/4735 → 200 (66 ms)

Target `restful-booker`, correlation ID `da470a8e-ca69-41df-a96a-c9b441d3f38f`, at 2026-12-05T12:24:09.723919+00:00

Response body:

```json
{
  "firstname": "qa-keep-e4f52f9b",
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

## 4. GET https://restful-booker.herokuapp.com/booking/4735 → 200 (66 ms)

Target `restful-booker`, correlation ID `42b84e13-78d3-4e18-8c39-ce0b6e1091db`, at 2026-12-05T12:24:09.791395+00:00

Response body:

```json
{
  "firstname": "qa-keep-e4f52f9b",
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

## 5. DELETE https://restful-booker.herokuapp.com/booking/4735 → 201 (66 ms)

Target `restful-booker`, correlation ID `5c051dd3-5a5f-4b11-9cfc-1121e3da0267`, at 2026-12-05T12:24:09.857688+00:00

Response body:

```text
Created
```

## 6. GET https://restful-booker.herokuapp.com/booking/4735 → 404 (67 ms)

Target `restful-booker`, correlation ID `be55a423-d517-4708-b82d-bcb21b4f91c2`, at 2026-12-05T12:24:09.924198+00:00

Response body:

```text
Not Found
```

