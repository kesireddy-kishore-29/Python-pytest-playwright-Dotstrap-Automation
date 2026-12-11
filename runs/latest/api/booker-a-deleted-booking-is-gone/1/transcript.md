# API transcript

## 1. POST https://restful-booker.herokuapp.com/booking → 200 (283 ms)

Target `restful-booker`, correlation ID `105a16af-c7a1-4fbe-a1b8-b73c77bf5178`, at 2026-12-11T19:57:01.658552+00:00

Request body:

```json
{
  "firstname": "qa-guest-4fa233eb",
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
  "bookingid": 3388,
  "booking": {
    "firstname": "qa-guest-4fa233eb",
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

## 2. DELETE https://restful-booker.herokuapp.com/booking/3388 → 201 (84 ms)

Target `restful-booker`, correlation ID `fc5dd2e0-d523-4698-9baf-802ff5dbe803`, at 2026-12-11T19:57:01.942304+00:00

Response body:

```text
Created
```

## 3. GET https://restful-booker.herokuapp.com/booking/3388 → 404 (83 ms)

Target `restful-booker`, correlation ID `472fe4cb-20cf-4db2-8ce6-773d7b4b993e`, at 2026-12-11T19:57:02.026030+00:00

Response body:

```text
Not Found
```

## 4. GET https://restful-booker.herokuapp.com/booking/3388 → 404 (83 ms)

Target `restful-booker`, correlation ID `ea6c9d81-8dfb-4c1c-9dc4-2d44207bc873`, at 2026-12-11T19:57:02.110421+00:00

Response body:

```text
Not Found
```

