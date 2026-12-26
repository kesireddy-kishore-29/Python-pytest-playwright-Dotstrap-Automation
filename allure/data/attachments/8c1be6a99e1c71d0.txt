# API transcript

## 1. POST https://restful-booker.herokuapp.com/booking → 200 (18 ms)

Target `restful-booker`, correlation ID `889fa749-8f36-455b-a01b-edc182346eba`, at 2026-12-26T10:28:03.662266+00:00

Request body:

```json
{
  "firstname": "qa-guest-4bf00ec9",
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
  "bookingid": 3741,
  "booking": {
    "firstname": "qa-guest-4bf00ec9",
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

## 2. PUT https://restful-booker.herokuapp.com/booking/3741 → 200 (4 ms)

Target `restful-booker`, correlation ID `5929a660-8aa9-42fc-b97e-56df1002aa45`, at 2026-12-26T10:28:03.680985+00:00

Request body:

```json
{
  "firstname": "qa-guest-12bce533",
  "lastname": "Lovelace",
  "totalprice": 99,
  "depositpaid": false,
  "bookingdates": {
    "checkin": "2027-01-09",
    "checkout": "2027-01-12"
  },
  "additionalneeds": "None"
}
```

Response body:

```json
{
  "firstname": "qa-guest-12bce533",
  "lastname": "Lovelace",
  "totalprice": 99,
  "depositpaid": false,
  "bookingdates": {
    "checkin": "2027-01-09",
    "checkout": "2027-01-12"
  },
  "additionalneeds": "None"
}
```

## 3. GET https://restful-booker.herokuapp.com/booking/3741 → 200 (4 ms)

Target `restful-booker`, correlation ID `78672f61-b290-4afa-bd9f-6eb63d9040b8`, at 2026-12-26T10:28:03.685308+00:00

Response body:

```json
{
  "firstname": "qa-guest-12bce533",
  "lastname": "Lovelace",
  "totalprice": 99,
  "depositpaid": false,
  "bookingdates": {
    "checkin": "2027-01-09",
    "checkout": "2027-01-12"
  },
  "additionalneeds": "None"
}
```

## 4. GET https://restful-booker.herokuapp.com/booking/3741 → 200 (4 ms)

Target `restful-booker`, correlation ID `be92774f-42a9-493b-bc00-b0116d1b4eac`, at 2026-12-26T10:28:03.689509+00:00

Response body:

```json
{
  "firstname": "qa-guest-12bce533",
  "lastname": "Lovelace",
  "totalprice": 99,
  "depositpaid": false,
  "bookingdates": {
    "checkin": "2027-01-09",
    "checkout": "2027-01-12"
  },
  "additionalneeds": "None"
}
```

## 5. DELETE https://restful-booker.herokuapp.com/booking/3741 → 201 (4 ms)

Target `restful-booker`, correlation ID `3453f730-8854-4e88-96ee-fdf24799972b`, at 2026-12-26T10:28:03.693273+00:00

Response body:

```text
Created
```

## 6. GET https://restful-booker.herokuapp.com/booking/3741 → 404 (5 ms)

Target `restful-booker`, correlation ID `1003531c-33d6-41e2-a24e-cd93faeec504`, at 2026-12-26T10:28:03.697081+00:00

Response body:

```text
Not Found
```

