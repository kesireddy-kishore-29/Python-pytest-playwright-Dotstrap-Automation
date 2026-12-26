# API transcript

## 1. POST https://restful-booker.herokuapp.com/booking → 200 (16 ms)

Target `restful-booker`, correlation ID `90bb2925-e740-42a8-b61e-a85eaaa40014`, at 2026-12-26T10:28:03.624534+00:00

Request body:

```json
{
  "firstname": "qa-guest-e10f8ede",
  "lastname": "Lovelace",
  "totalprice": 240,
  "depositpaid": true,
  "bookingdates": {
    "checkin": "2027-01-09",
    "checkout": "2027-01-12"
  },
  "additionalneeds": "Breakfast"
}
```

Response body:

```json
{
  "bookingid": 3739,
  "booking": {
    "firstname": "qa-guest-e10f8ede",
    "lastname": "Lovelace",
    "totalprice": 240,
    "depositpaid": true,
    "bookingdates": {
      "checkin": "2027-01-09",
      "checkout": "2027-01-12"
    },
    "additionalneeds": "Breakfast"
  }
}
```

## 2. DELETE https://restful-booker.herokuapp.com/booking/3739 → 201 (3 ms)

Target `restful-booker`, correlation ID `bd21acd8-997d-4fa4-bf57-2169cd993661`, at 2026-12-26T10:28:03.641612+00:00

Response body:

```text
Created
```

## 3. GET https://restful-booker.herokuapp.com/booking/3739 → 404 (3 ms)

Target `restful-booker`, correlation ID `9debf013-4a6b-4718-9fb9-2bcc57291e7b`, at 2026-12-26T10:28:03.644793+00:00

Response body:

```text
Not Found
```

## 4. GET https://restful-booker.herokuapp.com/booking/3739 → 404 (3 ms)

Target `restful-booker`, correlation ID `48a5c722-6442-4350-8e2a-1be939b1f3e2`, at 2026-12-26T10:28:03.648338+00:00

Response body:

```text
Not Found
```

