# API transcript

## 1. POST https://restful-booker.herokuapp.com/booking → 200 (245 ms)

Target `restful-booker`, correlation ID `1ca2dafd-9fd7-4a5a-8a9b-2a87bfed1060`, at 2026-12-05T12:24:09.450680+00:00

Request body:

```json
{
  "firstname": "qa-guest-0312abaa",
  "lastname": "Lovelace",
  "totalprice": 240,
  "depositpaid": true,
  "bookingdates": {
    "checkin": "2026-12-19",
    "checkout": "2026-12-22"
  },
  "additionalneeds": "Breakfast"
}
```

Response body:

```json
{
  "bookingid": 4739,
  "booking": {
    "firstname": "qa-guest-0312abaa",
    "lastname": "Lovelace",
    "totalprice": 240,
    "depositpaid": true,
    "bookingdates": {
      "checkin": "2026-12-19",
      "checkout": "2026-12-22"
    },
    "additionalneeds": "Breakfast"
  }
}
```

## 2. DELETE https://restful-booker.herokuapp.com/booking/4739 → 201 (80 ms)

Target `restful-booker`, correlation ID `c426b6ac-c6e7-40c4-9aee-8258e8343114`, at 2026-12-05T12:24:09.695941+00:00

Response body:

```text
Created
```

## 3. GET https://restful-booker.herokuapp.com/booking/4739 → 404 (80 ms)

Target `restful-booker`, correlation ID `40f61e33-b86f-4e31-a5ef-3aea2d586875`, at 2026-12-05T12:24:09.776224+00:00

Response body:

```text
Not Found
```

## 4. GET https://restful-booker.herokuapp.com/booking/4739 → 404 (80 ms)

Target `restful-booker`, correlation ID `ee17eb88-916c-457c-9c95-522169c6257b`, at 2026-12-05T12:24:09.856311+00:00

Response body:

```text
Not Found
```

