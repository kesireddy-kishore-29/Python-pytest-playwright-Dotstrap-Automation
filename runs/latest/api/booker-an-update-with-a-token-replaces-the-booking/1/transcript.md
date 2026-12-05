# API transcript

## 1. POST https://restful-booker.herokuapp.com/booking → 200 (207 ms)

Target `restful-booker`, correlation ID `3c342da7-36d5-4a01-9009-e130d1e108e6`, at 2026-12-05T12:24:10.000886+00:00

Request body:

```json
{
  "firstname": "qa-guest-c2cb6a03",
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
  "bookingid": 4790,
  "booking": {
    "firstname": "qa-guest-c2cb6a03",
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

## 2. PUT https://restful-booker.herokuapp.com/booking/4790 → 200 (67 ms)

Target `restful-booker`, correlation ID `5f852364-92b9-4511-b3ec-28ff5ba2e6e1`, at 2026-12-05T12:24:10.208418+00:00

Request body:

```json
{
  "firstname": "qa-guest-0e43579d",
  "lastname": "Lovelace",
  "totalprice": 99,
  "depositpaid": false,
  "bookingdates": {
    "checkin": "2026-12-19",
    "checkout": "2026-12-22"
  },
  "additionalneeds": "None"
}
```

Response body:

```json
{
  "firstname": "qa-guest-0e43579d",
  "lastname": "Lovelace",
  "totalprice": 99,
  "depositpaid": false,
  "bookingdates": {
    "checkin": "2026-12-19",
    "checkout": "2026-12-22"
  },
  "additionalneeds": "None"
}
```

## 3. GET https://restful-booker.herokuapp.com/booking/4790 → 200 (67 ms)

Target `restful-booker`, correlation ID `c6882ca1-14a1-4e71-a8ea-d81d3bb1ce6d`, at 2026-12-05T12:24:10.276309+00:00

Response body:

```json
{
  "firstname": "qa-guest-0e43579d",
  "lastname": "Lovelace",
  "totalprice": 99,
  "depositpaid": false,
  "bookingdates": {
    "checkin": "2026-12-19",
    "checkout": "2026-12-22"
  },
  "additionalneeds": "None"
}
```

## 4. GET https://restful-booker.herokuapp.com/booking/4790 → 200 (67 ms)

Target `restful-booker`, correlation ID `4262bdf9-ffb0-4e62-b138-716c2de3712c`, at 2026-12-05T12:24:10.344244+00:00

Response body:

```json
{
  "firstname": "qa-guest-0e43579d",
  "lastname": "Lovelace",
  "totalprice": 99,
  "depositpaid": false,
  "bookingdates": {
    "checkin": "2026-12-19",
    "checkout": "2026-12-22"
  },
  "additionalneeds": "None"
}
```

## 5. DELETE https://restful-booker.herokuapp.com/booking/4790 → 201 (67 ms)

Target `restful-booker`, correlation ID `afe417d9-e71c-4440-96ea-9ee5d0fa9479`, at 2026-12-05T12:24:10.411393+00:00

Response body:

```text
Created
```

## 6. GET https://restful-booker.herokuapp.com/booking/4790 → 404 (67 ms)

Target `restful-booker`, correlation ID `13a8ac1d-92a8-404c-b173-41d846e95595`, at 2026-12-05T12:24:10.478842+00:00

Response body:

```text
Not Found
```

