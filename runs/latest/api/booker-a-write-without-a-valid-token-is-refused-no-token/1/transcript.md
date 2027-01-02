# API transcript

## 1. POST https://restful-booker.herokuapp.com/booking → 200 (55 ms)

Target `restful-booker`, correlation ID `55d89ec2-a648-4dbb-b1a3-d104578e10b0`, at 2027-01-02T10:41:18.116341+00:00

Request body:

```json
{
  "firstname": "qa-keep-54180e5d",
  "lastname": "Lovelace",
  "totalprice": 240,
  "depositpaid": true,
  "bookingdates": {
    "checkin": "2027-01-16",
    "checkout": "2027-01-19"
  },
  "additionalneeds": "Breakfast"
}
```

Response body:

```json
{
  "bookingid": 183,
  "booking": {
    "firstname": "qa-keep-54180e5d",
    "lastname": "Lovelace",
    "totalprice": 240,
    "depositpaid": true,
    "bookingdates": {
      "checkin": "2027-01-16",
      "checkout": "2027-01-19"
    },
    "additionalneeds": "Breakfast"
  }
}
```

## 2. PUT https://restful-booker.herokuapp.com/booking/183 → 403 (8 ms)

Target `restful-booker`, correlation ID `f274012b-b878-4937-b6db-21c85b73e995`, at 2027-01-02T10:41:18.172106+00:00

Request body:

```json
{
  "firstname": "qa-changed-e7a09619",
  "lastname": "Lovelace",
  "totalprice": 240,
  "depositpaid": true,
  "bookingdates": {
    "checkin": "2027-01-16",
    "checkout": "2027-01-19"
  },
  "additionalneeds": "Breakfast"
}
```

Response body:

```text
Forbidden
```

## 3. GET https://restful-booker.herokuapp.com/booking/183 → 200 (8 ms)

Target `restful-booker`, correlation ID `03cff5f4-68a0-4384-946f-06fbba9ab5dc`, at 2027-01-02T10:41:18.180452+00:00

Response body:

```json
{
  "firstname": "qa-keep-54180e5d",
  "lastname": "Lovelace",
  "totalprice": 240,
  "depositpaid": true,
  "bookingdates": {
    "checkin": "2027-01-16",
    "checkout": "2027-01-19"
  },
  "additionalneeds": "Breakfast"
}
```

## 4. GET https://restful-booker.herokuapp.com/booking/183 → 200 (8 ms)

Target `restful-booker`, correlation ID `c1e39e6f-397a-47b0-a899-df8ee85fe86d`, at 2027-01-02T10:41:18.189492+00:00

Response body:

```json
{
  "firstname": "qa-keep-54180e5d",
  "lastname": "Lovelace",
  "totalprice": 240,
  "depositpaid": true,
  "bookingdates": {
    "checkin": "2027-01-16",
    "checkout": "2027-01-19"
  },
  "additionalneeds": "Breakfast"
}
```

## 5. DELETE https://restful-booker.herokuapp.com/booking/183 → 201 (8 ms)

Target `restful-booker`, correlation ID `7a9dcc0e-e777-4cc1-b5e7-f440e14e9cd9`, at 2027-01-02T10:41:18.197790+00:00

Response body:

```text
Created
```

## 6. GET https://restful-booker.herokuapp.com/booking/183 → 404 (8 ms)

Target `restful-booker`, correlation ID `2e72d13d-470d-4ebb-b014-be26345c9d5f`, at 2027-01-02T10:41:18.205735+00:00

Response body:

```text
Not Found
```

