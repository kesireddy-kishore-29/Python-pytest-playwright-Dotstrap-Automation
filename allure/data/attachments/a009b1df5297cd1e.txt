# API transcript

## 1. POST https://restful-booker.herokuapp.com/booking → 200 (156 ms)

Target `restful-booker`, correlation ID `8a67d479-36c3-4b89-9c58-8931693d63d6`, at 2026-12-19T09:30:43.229759+00:00

Request body:

```json
{
  "firstname": "qa-guest-bd8e8145",
  "lastname": "Lovelace",
  "totalprice": 240,
  "depositpaid": true,
  "bookingdates": {
    "checkin": "2027-01-02",
    "checkout": "2027-01-05"
  },
  "additionalneeds": "Late check-in"
}
```

Response body:

```json
{
  "bookingid": 5304,
  "booking": {
    "firstname": "qa-guest-bd8e8145",
    "lastname": "Lovelace",
    "totalprice": 240,
    "depositpaid": true,
    "bookingdates": {
      "checkin": "2027-01-02",
      "checkout": "2027-01-05"
    },
    "additionalneeds": "Late check-in"
  }
}
```

## 2. GET https://restful-booker.herokuapp.com/booking/5304 → 200 (34 ms)

Target `restful-booker`, correlation ID `bb228fe5-c7f1-45aa-bbd2-619221dd5d2f`, at 2026-12-19T09:30:43.386045+00:00

Response body:

```json
{
  "firstname": "qa-guest-bd8e8145",
  "lastname": "Lovelace",
  "totalprice": 240,
  "depositpaid": true,
  "bookingdates": {
    "checkin": "2027-01-02",
    "checkout": "2027-01-05"
  },
  "additionalneeds": "Late check-in"
}
```

## 3. GET https://restful-booker.herokuapp.com/booking/5304 → 200 (34 ms)

Target `restful-booker`, correlation ID `9f58234a-16cb-460a-9333-5922682d8183`, at 2026-12-19T09:30:43.421132+00:00

Response body:

```json
{
  "firstname": "qa-guest-bd8e8145",
  "lastname": "Lovelace",
  "totalprice": 240,
  "depositpaid": true,
  "bookingdates": {
    "checkin": "2027-01-02",
    "checkout": "2027-01-05"
  },
  "additionalneeds": "Late check-in"
}
```

## 4. DELETE https://restful-booker.herokuapp.com/booking/5304 → 201 (34 ms)

Target `restful-booker`, correlation ID `fe1ddf28-33ef-40fb-adcb-bb5682ea1658`, at 2026-12-19T09:30:43.455537+00:00

Response body:

```text
Created
```

## 5. GET https://restful-booker.herokuapp.com/booking/5304 → 404 (34 ms)

Target `restful-booker`, correlation ID `62aac2b4-474e-4fee-8d0c-1dd023ce4eb9`, at 2026-12-19T09:30:43.489800+00:00

Response body:

```text
Not Found
```

