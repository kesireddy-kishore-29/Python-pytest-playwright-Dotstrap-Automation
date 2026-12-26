# API transcript

## 1. POST https://restful-booker.herokuapp.com/booking → 200 (15 ms)

Target `restful-booker`, correlation ID `0fe7cbf5-523b-4217-93e5-82db2fb30704`, at 2026-12-26T10:28:03.624760+00:00

Request body:

```json
{
  "firstname": "qa-guest-7f020a50",
  "lastname": "Lovelace",
  "totalprice": 240,
  "depositpaid": true,
  "bookingdates": {
    "checkin": "2027-01-09",
    "checkout": "2027-01-12"
  },
  "additionalneeds": "Late check-in"
}
```

Response body:

```json
{
  "bookingid": 3738,
  "booking": {
    "firstname": "qa-guest-7f020a50",
    "lastname": "Lovelace",
    "totalprice": 240,
    "depositpaid": true,
    "bookingdates": {
      "checkin": "2027-01-09",
      "checkout": "2027-01-12"
    },
    "additionalneeds": "Late check-in"
  }
}
```

## 2. GET https://restful-booker.herokuapp.com/booking/3738 → 200 (3 ms)

Target `restful-booker`, correlation ID `431906fc-d611-429c-82db-085820722933`, at 2026-12-26T10:28:03.640219+00:00

Response body:

```json
{
  "firstname": "qa-guest-7f020a50",
  "lastname": "Lovelace",
  "totalprice": 240,
  "depositpaid": true,
  "bookingdates": {
    "checkin": "2027-01-09",
    "checkout": "2027-01-12"
  },
  "additionalneeds": "Late check-in"
}
```

## 3. GET https://restful-booker.herokuapp.com/booking/3738 → 200 (3 ms)

Target `restful-booker`, correlation ID `72f974e9-47a8-4066-827c-1d07ea2ed9d5`, at 2026-12-26T10:28:03.644200+00:00

Response body:

```json
{
  "firstname": "qa-guest-7f020a50",
  "lastname": "Lovelace",
  "totalprice": 240,
  "depositpaid": true,
  "bookingdates": {
    "checkin": "2027-01-09",
    "checkout": "2027-01-12"
  },
  "additionalneeds": "Late check-in"
}
```

## 4. DELETE https://restful-booker.herokuapp.com/booking/3738 → 201 (3 ms)

Target `restful-booker`, correlation ID `4604b673-8cc8-4c44-a2ca-e747ea6440bb`, at 2026-12-26T10:28:03.647615+00:00

Response body:

```text
Created
```

## 5. GET https://restful-booker.herokuapp.com/booking/3738 → 404 (3 ms)

Target `restful-booker`, correlation ID `aa45877e-f94c-46f1-b991-18ad97dea307`, at 2026-12-26T10:28:03.651103+00:00

Response body:

```text
Not Found
```

