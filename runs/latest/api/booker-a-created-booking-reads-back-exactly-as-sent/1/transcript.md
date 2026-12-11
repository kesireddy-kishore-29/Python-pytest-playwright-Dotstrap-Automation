# API transcript

## 1. POST https://restful-booker.herokuapp.com/booking → 200 (307 ms)

Target `restful-booker`, correlation ID `d3bd2963-575b-4071-bc09-b75ca377de66`, at 2026-12-11T19:57:01.548787+00:00

Request body:

```json
{
  "firstname": "qa-guest-9eecab75",
  "lastname": "Lovelace",
  "totalprice": 240,
  "depositpaid": true,
  "bookingdates": {
    "checkin": "2026-12-25",
    "checkout": "2026-12-28"
  },
  "additionalneeds": "Late check-in"
}
```

Response body:

```json
{
  "bookingid": 3386,
  "booking": {
    "firstname": "qa-guest-9eecab75",
    "lastname": "Lovelace",
    "totalprice": 240,
    "depositpaid": true,
    "bookingdates": {
      "checkin": "2026-12-25",
      "checkout": "2026-12-28"
    },
    "additionalneeds": "Late check-in"
  }
}
```

## 2. GET https://restful-booker.herokuapp.com/booking/3386 → 200 (83 ms)

Target `restful-booker`, correlation ID `fea91343-2556-4c8b-b2e1-43772e8b3cc2`, at 2026-12-11T19:57:01.856669+00:00

Response body:

```json
{
  "firstname": "qa-guest-9eecab75",
  "lastname": "Lovelace",
  "totalprice": 240,
  "depositpaid": true,
  "bookingdates": {
    "checkin": "2026-12-25",
    "checkout": "2026-12-28"
  },
  "additionalneeds": "Late check-in"
}
```

## 3. GET https://restful-booker.herokuapp.com/booking/3386 → 200 (84 ms)

Target `restful-booker`, correlation ID `63159fee-acb1-496b-98e4-7627b3357225`, at 2026-12-11T19:57:01.941021+00:00

Response body:

```json
{
  "firstname": "qa-guest-9eecab75",
  "lastname": "Lovelace",
  "totalprice": 240,
  "depositpaid": true,
  "bookingdates": {
    "checkin": "2026-12-25",
    "checkout": "2026-12-28"
  },
  "additionalneeds": "Late check-in"
}
```

## 4. DELETE https://restful-booker.herokuapp.com/booking/3386 → 201 (83 ms)

Target `restful-booker`, correlation ID `67da870a-f054-455f-ad08-9dd96f4a411d`, at 2026-12-11T19:57:02.025682+00:00

Response body:

```text
Created
```

## 5. GET https://restful-booker.herokuapp.com/booking/3386 → 404 (85 ms)

Target `restful-booker`, correlation ID `84f1b8a6-f28b-4604-be1d-2a754026e3af`, at 2026-12-11T19:57:02.109238+00:00

Response body:

```text
Not Found
```

