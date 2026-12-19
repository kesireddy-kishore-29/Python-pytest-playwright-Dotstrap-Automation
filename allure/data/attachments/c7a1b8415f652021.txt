# API transcript

## 1. POST https://restful-booker.herokuapp.com/booking → 200 (158 ms)

Target `restful-booker`, correlation ID `d54038a4-d03c-425d-8015-920d942ae77e`, at 2026-12-19T09:30:43.223647+00:00

Request body:

```json
{
  "firstname": "qa-keep-a682627b",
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
  "bookingid": 5302,
  "booking": {
    "firstname": "qa-keep-a682627b",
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

## 2. PUT https://restful-booker.herokuapp.com/booking/5302 → 403 (34 ms)

Target `restful-booker`, correlation ID `7c0d1781-dab5-44db-8ed6-119bcb1e78e4`, at 2026-12-19T09:30:43.382129+00:00

Request body:

```json
{
  "firstname": "qa-changed-658cac4d",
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

## 3. GET https://restful-booker.herokuapp.com/booking/5302 → 200 (35 ms)

Target `restful-booker`, correlation ID `685e25d9-f225-4b2b-8f43-bbecae7687f0`, at 2026-12-19T09:30:43.416854+00:00

Response body:

```json
{
  "firstname": "qa-keep-a682627b",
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

## 4. GET https://restful-booker.herokuapp.com/booking/5302 → 200 (35 ms)

Target `restful-booker`, correlation ID `1dee6428-bfd2-45bd-a870-7109b6b22187`, at 2026-12-19T09:30:43.453131+00:00

Response body:

```json
{
  "firstname": "qa-keep-a682627b",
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

## 5. DELETE https://restful-booker.herokuapp.com/booking/5302 → 201 (34 ms)

Target `restful-booker`, correlation ID `46e8aadd-5393-4965-828d-1fcc946d20be`, at 2026-12-19T09:30:43.488025+00:00

Response body:

```text
Created
```

## 6. GET https://restful-booker.herokuapp.com/booking/5302 → 404 (35 ms)

Target `restful-booker`, correlation ID `8bf7c7bf-2c08-442e-abdf-371cb1af8171`, at 2026-12-19T09:30:43.522748+00:00

Response body:

```text
Not Found
```

