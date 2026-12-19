# API transcript

## 1. POST https://restful-booker.herokuapp.com/booking → 200 (120 ms)

Target `restful-booker`, correlation ID `50933682-9297-484f-9687-dc4b5456ac49`, at 2026-12-19T09:30:43.564759+00:00

Request body:

```json
{
  "firstname": "qa-keep-5d2ac70c",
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
  "bookingid": 5309,
  "booking": {
    "firstname": "qa-keep-5d2ac70c",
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

## 2. PUT https://restful-booker.herokuapp.com/booking/5309 → 403 (35 ms)

Target `restful-booker`, correlation ID `eb2047cc-c821-46f9-8203-1f17f807d1f9`, at 2026-12-19T09:30:43.685352+00:00

Request body:

```json
{
  "firstname": "qa-changed-1276b94b",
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

```text
Forbidden
```

## 3. GET https://restful-booker.herokuapp.com/booking/5309 → 200 (35 ms)

Target `restful-booker`, correlation ID `89a57999-5fb8-48c0-b018-2396e5cf6880`, at 2026-12-19T09:30:43.720916+00:00

Response body:

```json
{
  "firstname": "qa-keep-5d2ac70c",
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

## 4. GET https://restful-booker.herokuapp.com/booking/5309 → 200 (35 ms)

Target `restful-booker`, correlation ID `df238a34-94ef-403a-9e03-3b1129afec8c`, at 2026-12-19T09:30:43.757925+00:00

Response body:

```json
{
  "firstname": "qa-keep-5d2ac70c",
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

## 5. DELETE https://restful-booker.herokuapp.com/booking/5309 → 201 (35 ms)

Target `restful-booker`, correlation ID `2a78314a-ecb0-486e-9192-ffcd9c85266b`, at 2026-12-19T09:30:43.793725+00:00

Response body:

```text
Created
```

## 6. GET https://restful-booker.herokuapp.com/booking/5309 → 404 (36 ms)

Target `restful-booker`, correlation ID `fa2a15fe-c4ce-4cac-a9c7-27ede6429777`, at 2026-12-19T09:30:43.829029+00:00

Response body:

```text
Not Found
```

