# API transcript

## 1. POST https://restful-booker.herokuapp.com/booking → 200 (142 ms)

Target `restful-booker`, correlation ID `011c9c3e-5153-4666-9d0e-7c1a853f6f15`, at 2026-12-19T09:30:43.530154+00:00

Request body:

```json
{
  "firstname": "qa-guest-1a5e2889",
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
  "bookingid": 5308,
  "booking": {
    "firstname": "qa-guest-1a5e2889",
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

## 2. PUT https://restful-booker.herokuapp.com/booking/5308 → 200 (35 ms)

Target `restful-booker`, correlation ID `594d4e9b-3cf1-44a3-acb8-1fab44c5a5d2`, at 2026-12-19T09:30:43.673101+00:00

Request body:

```json
{
  "firstname": "qa-guest-ddc4c628",
  "lastname": "Lovelace",
  "totalprice": 99,
  "depositpaid": false,
  "bookingdates": {
    "checkin": "2027-01-02",
    "checkout": "2027-01-05"
  },
  "additionalneeds": "None"
}
```

Response body:

```json
{
  "firstname": "qa-guest-ddc4c628",
  "lastname": "Lovelace",
  "totalprice": 99,
  "depositpaid": false,
  "bookingdates": {
    "checkin": "2027-01-02",
    "checkout": "2027-01-05"
  },
  "additionalneeds": "None"
}
```

## 3. GET https://restful-booker.herokuapp.com/booking/5308 → 200 (36 ms)

Target `restful-booker`, correlation ID `590de2de-fd5f-406e-9acd-48ee1a6e3776`, at 2026-12-19T09:30:43.708565+00:00

Response body:

```json
{
  "firstname": "qa-guest-ddc4c628",
  "lastname": "Lovelace",
  "totalprice": 99,
  "depositpaid": false,
  "bookingdates": {
    "checkin": "2027-01-02",
    "checkout": "2027-01-05"
  },
  "additionalneeds": "None"
}
```

## 4. GET https://restful-booker.herokuapp.com/booking/5308 → 200 (35 ms)

Target `restful-booker`, correlation ID `4768f16f-2ea9-4157-ad98-1ca6395507a3`, at 2026-12-19T09:30:43.745161+00:00

Response body:

```json
{
  "firstname": "qa-guest-ddc4c628",
  "lastname": "Lovelace",
  "totalprice": 99,
  "depositpaid": false,
  "bookingdates": {
    "checkin": "2027-01-02",
    "checkout": "2027-01-05"
  },
  "additionalneeds": "None"
}
```

## 5. DELETE https://restful-booker.herokuapp.com/booking/5308 → 201 (35 ms)

Target `restful-booker`, correlation ID `77a62e8b-464c-4d35-8e95-66056ff971a8`, at 2026-12-19T09:30:43.780404+00:00

Response body:

```text
Created
```

## 6. GET https://restful-booker.herokuapp.com/booking/5308 → 404 (35 ms)

Target `restful-booker`, correlation ID `6e50a18a-9afa-4d18-840d-f7b405757f14`, at 2026-12-19T09:30:43.815424+00:00

Response body:

```text
Not Found
```

