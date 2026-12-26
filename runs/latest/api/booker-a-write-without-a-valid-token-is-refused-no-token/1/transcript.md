# API transcript

## 1. POST https://restful-booker.herokuapp.com/booking → 200 (19 ms)

Target `restful-booker`, correlation ID `27ea9dc3-95c1-4559-9de6-414258af6c4d`, at 2026-12-26T10:28:03.625150+00:00

Request body:

```json
{
  "firstname": "qa-keep-945625f0",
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
  "bookingid": 3740,
  "booking": {
    "firstname": "qa-keep-945625f0",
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

## 2. PUT https://restful-booker.herokuapp.com/booking/3740 → 403 (5 ms)

Target `restful-booker`, correlation ID `b45454f1-69bf-41b1-9f9b-2dae4af8af3e`, at 2026-12-26T10:28:03.645060+00:00

Request body:

```json
{
  "firstname": "qa-changed-57933e0b",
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

```text
Forbidden
```

## 3. GET https://restful-booker.herokuapp.com/booking/3740 → 200 (4 ms)

Target `restful-booker`, correlation ID `a9be1f3a-2b29-4fa5-b875-12b52e9f9623`, at 2026-12-26T10:28:03.650581+00:00

Response body:

```json
{
  "firstname": "qa-keep-945625f0",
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

## 4. GET https://restful-booker.herokuapp.com/booking/3740 → 200 (4 ms)

Target `restful-booker`, correlation ID `38d6748c-6bcd-4949-83d7-139b8859dd9c`, at 2026-12-26T10:28:03.655548+00:00

Response body:

```json
{
  "firstname": "qa-keep-945625f0",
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

## 5. DELETE https://restful-booker.herokuapp.com/booking/3740 → 201 (4 ms)

Target `restful-booker`, correlation ID `77498976-5cf7-4657-9b76-e0b22fdd7a9c`, at 2026-12-26T10:28:03.659613+00:00

Response body:

```text
Created
```

## 6. GET https://restful-booker.herokuapp.com/booking/3740 → 404 (3 ms)

Target `restful-booker`, correlation ID `7b1496ed-5a1b-49c7-9e83-f1f45d5308b3`, at 2026-12-26T10:28:03.663326+00:00

Response body:

```text
Not Found
```

