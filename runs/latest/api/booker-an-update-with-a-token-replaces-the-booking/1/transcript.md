# API transcript

## 1. POST https://restful-booker.herokuapp.com/booking → 200 (334 ms)

Target `restful-booker`, correlation ID `a628b39e-4b95-49fa-ac9d-3fb15640a5dd`, at 2026-12-11T19:57:02.206022+00:00

Request body:

```json
{
  "firstname": "qa-guest-c08e8e9f",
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
  "bookingid": 3401,
  "booking": {
    "firstname": "qa-guest-c08e8e9f",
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

## 2. PUT https://restful-booker.herokuapp.com/booking/3401 → 200 (88 ms)

Target `restful-booker`, correlation ID `6c0be085-6af6-44c6-bd76-a50b0b4ee392`, at 2026-12-11T19:57:02.541207+00:00

Request body:

```json
{
  "firstname": "qa-guest-f6230fd5",
  "lastname": "Lovelace",
  "totalprice": 99,
  "depositpaid": false,
  "bookingdates": {
    "checkin": "2026-12-25",
    "checkout": "2026-12-28"
  },
  "additionalneeds": "None"
}
```

Response body:

```json
{
  "firstname": "qa-guest-f6230fd5",
  "lastname": "Lovelace",
  "totalprice": 99,
  "depositpaid": false,
  "bookingdates": {
    "checkin": "2026-12-25",
    "checkout": "2026-12-28"
  },
  "additionalneeds": "None"
}
```

## 3. GET https://restful-booker.herokuapp.com/booking/3401 → 200 (88 ms)

Target `restful-booker`, correlation ID `ff656b03-7d32-4d96-ae6b-a36e99f37296`, at 2026-12-11T19:57:02.629698+00:00

Response body:

```json
{
  "firstname": "qa-guest-f6230fd5",
  "lastname": "Lovelace",
  "totalprice": 99,
  "depositpaid": false,
  "bookingdates": {
    "checkin": "2026-12-25",
    "checkout": "2026-12-28"
  },
  "additionalneeds": "None"
}
```

## 4. GET https://restful-booker.herokuapp.com/booking/3401 → 200 (89 ms)

Target `restful-booker`, correlation ID `8996c0d6-6ee9-4909-9884-e0aa76884654`, at 2026-12-11T19:57:02.718875+00:00

Response body:

```json
{
  "firstname": "qa-guest-f6230fd5",
  "lastname": "Lovelace",
  "totalprice": 99,
  "depositpaid": false,
  "bookingdates": {
    "checkin": "2026-12-25",
    "checkout": "2026-12-28"
  },
  "additionalneeds": "None"
}
```

## 5. DELETE https://restful-booker.herokuapp.com/booking/3401 → 201 (87 ms)

Target `restful-booker`, correlation ID `9bdec041-678a-4e68-b36a-e58b64088d74`, at 2026-12-11T19:57:02.808080+00:00

Response body:

```text
Created
```

## 6. GET https://restful-booker.herokuapp.com/booking/3401 → 404 (88 ms)

Target `restful-booker`, correlation ID `46568d42-42dd-4413-988f-953c97709214`, at 2026-12-11T19:57:02.895562+00:00

Response body:

```text
Not Found
```

