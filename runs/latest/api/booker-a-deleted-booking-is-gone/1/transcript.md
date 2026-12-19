# API transcript

## 1. POST https://restful-booker.herokuapp.com/booking → 200 (163 ms)

Target `restful-booker`, correlation ID `a194bacd-39df-487b-a084-5411961218ef`, at 2026-12-19T09:30:43.219606+00:00

Request body:

```json
{
  "firstname": "qa-guest-cabf1321",
  "lastname": "Lovelace",
  "totalprice": 240,
  "depositpaid": true,
  "bookingdates": {
    "checkin": "2027-01-02",
    "checkout": "2027-01-05"
  },
  "additionalneeds": "Breakfast"
}
```

Response body:

```json
{
  "bookingid": 5303,
  "booking": {
    "firstname": "qa-guest-cabf1321",
    "lastname": "Lovelace",
    "totalprice": 240,
    "depositpaid": true,
    "bookingdates": {
      "checkin": "2027-01-02",
      "checkout": "2027-01-05"
    },
    "additionalneeds": "Breakfast"
  }
}
```

## 2. DELETE https://restful-booker.herokuapp.com/booking/5303 → 201 (35 ms)

Target `restful-booker`, correlation ID `ace5aabc-a01a-4d42-9593-cdd352c1f3a9`, at 2026-12-19T09:30:43.382899+00:00

Response body:

```text
Created
```

## 3. GET https://restful-booker.herokuapp.com/booking/5303 → 404 (35 ms)

Target `restful-booker`, correlation ID `bed0cca1-17d1-4cca-ad93-351d032050c6`, at 2026-12-19T09:30:43.417819+00:00

Response body:

```text
Not Found
```

## 4. GET https://restful-booker.herokuapp.com/booking/5303 → 404 (35 ms)

Target `restful-booker`, correlation ID `bb55944e-bb3d-4c08-a032-f1585e991a1c`, at 2026-12-19T09:30:43.453733+00:00

Response body:

```text
Not Found
```

