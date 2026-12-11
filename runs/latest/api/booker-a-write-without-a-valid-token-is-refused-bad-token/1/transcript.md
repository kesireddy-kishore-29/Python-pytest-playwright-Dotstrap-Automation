# API transcript

## 1. POST https://restful-booker.herokuapp.com/booking → 200 (286 ms)

Target `restful-booker`, correlation ID `ea5e1c77-4625-4556-bab7-b6c63406353b`, at 2026-12-11T19:57:02.376235+00:00

Request body:

```json
{
  "firstname": "qa-keep-bba4678a",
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
  "bookingid": 3402,
  "booking": {
    "firstname": "qa-keep-bba4678a",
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

## 2. PUT https://restful-booker.herokuapp.com/booking/3402 → 403 (85 ms)

Target `restful-booker`, correlation ID `ff7c9541-efc7-4c3c-8cd3-15bc0e38b8d1`, at 2026-12-11T19:57:02.663855+00:00

Request body:

```json
{
  "firstname": "qa-changed-6e843148",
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

```text
Forbidden
```

## 3. GET https://restful-booker.herokuapp.com/booking/3402 → 200 (85 ms)

Target `restful-booker`, correlation ID `de0b5704-0c79-4f5f-a34d-25ca9312f3b6`, at 2026-12-11T19:57:02.749849+00:00

Response body:

```json
{
  "firstname": "qa-keep-bba4678a",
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

## 4. GET https://restful-booker.herokuapp.com/booking/3402 → 200 (84 ms)

Target `restful-booker`, correlation ID `464ebcc6-7df3-4f04-8b9d-701e7618f8f4`, at 2026-12-11T19:57:02.837850+00:00

Response body:

```json
{
  "firstname": "qa-keep-bba4678a",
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

## 5. DELETE https://restful-booker.herokuapp.com/booking/3402 → 201 (85 ms)

Target `restful-booker`, correlation ID `7cbc6039-5ba1-4814-841e-61a72af873c6`, at 2026-12-11T19:57:02.922400+00:00

Response body:

```text
Created
```

## 6. GET https://restful-booker.herokuapp.com/booking/3402 → 404 (85 ms)

Target `restful-booker`, correlation ID `192ebb02-77c7-4315-afa4-75c92cdcb9d0`, at 2026-12-11T19:57:03.007654+00:00

Response body:

```text
Not Found
```

