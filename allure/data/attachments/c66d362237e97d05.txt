# API transcript

## 1. POST https://restful-booker.herokuapp.com/booking → 200 (42 ms)

Target `restful-booker`, correlation ID `970742df-652e-4d92-95f4-f79c95b39bb3`, at 2027-01-02T10:41:18.120439+00:00

Request body:

```json
{
  "firstname": "qa-guest-08e6c982",
  "lastname": "Lovelace",
  "totalprice": 240,
  "depositpaid": true,
  "bookingdates": {
    "checkin": "2027-01-16",
    "checkout": "2027-01-19"
  },
  "additionalneeds": "Late check-in"
}
```

Response body:

```json
{
  "bookingid": 182,
  "booking": {
    "firstname": "qa-guest-08e6c982",
    "lastname": "Lovelace",
    "totalprice": 240,
    "depositpaid": true,
    "bookingdates": {
      "checkin": "2027-01-16",
      "checkout": "2027-01-19"
    },
    "additionalneeds": "Late check-in"
  }
}
```

## 2. GET https://restful-booker.herokuapp.com/booking/182 → 200 (8 ms)

Target `restful-booker`, correlation ID `1d6de009-ce09-41a6-b1e9-6b438d97bedc`, at 2027-01-02T10:41:18.162795+00:00

Response body:

```json
{
  "firstname": "qa-guest-08e6c982",
  "lastname": "Lovelace",
  "totalprice": 240,
  "depositpaid": true,
  "bookingdates": {
    "checkin": "2027-01-16",
    "checkout": "2027-01-19"
  },
  "additionalneeds": "Late check-in"
}
```

## 3. GET https://restful-booker.herokuapp.com/booking/182 → 200 (8 ms)

Target `restful-booker`, correlation ID `71f1fa1b-d6b7-49c5-93b7-4f1c83d99a21`, at 2027-01-02T10:41:18.172113+00:00

Response body:

```json
{
  "firstname": "qa-guest-08e6c982",
  "lastname": "Lovelace",
  "totalprice": 240,
  "depositpaid": true,
  "bookingdates": {
    "checkin": "2027-01-16",
    "checkout": "2027-01-19"
  },
  "additionalneeds": "Late check-in"
}
```

## 4. DELETE https://restful-booker.herokuapp.com/booking/182 → 201 (9 ms)

Target `restful-booker`, correlation ID `0b93e3dc-fa55-4220-b592-cdddc9ff9182`, at 2027-01-02T10:41:18.180373+00:00

Response body:

```text
Created
```

## 5. GET https://restful-booker.herokuapp.com/booking/182 → 404 (8 ms)

Target `restful-booker`, correlation ID `a9fdaaa3-07b0-4acd-88f4-e3dc88e6573b`, at 2027-01-02T10:41:18.189876+00:00

Response body:

```text
Not Found
```

