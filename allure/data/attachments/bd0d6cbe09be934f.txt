# API transcript

## 1. POST https://restful-booker.herokuapp.com/booking → 200 (49 ms)

Target `restful-booker`, correlation ID `43546e92-2b70-4ad0-98ce-4982c93ae62e`, at 2027-01-02T10:41:18.204973+00:00

Request body:

```json
{
  "firstname": "qa-guest-cd3fe5c2",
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
  "bookingid": 185,
  "booking": {
    "firstname": "qa-guest-cd3fe5c2",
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

## 2. PUT https://restful-booker.herokuapp.com/booking/185 → 200 (9 ms)

Target `restful-booker`, correlation ID `1ea8165f-54ce-4203-a43d-f18f07392e49`, at 2027-01-02T10:41:18.254517+00:00

Request body:

```json
{
  "firstname": "qa-guest-7b2448e2",
  "lastname": "Lovelace",
  "totalprice": 99,
  "depositpaid": false,
  "bookingdates": {
    "checkin": "2027-01-16",
    "checkout": "2027-01-19"
  },
  "additionalneeds": "None"
}
```

Response body:

```json
{
  "firstname": "qa-guest-7b2448e2",
  "lastname": "Lovelace",
  "totalprice": 99,
  "depositpaid": false,
  "bookingdates": {
    "checkin": "2027-01-16",
    "checkout": "2027-01-19"
  },
  "additionalneeds": "None"
}
```

## 3. GET https://restful-booker.herokuapp.com/booking/185 → 200 (8 ms)

Target `restful-booker`, correlation ID `091a8ac9-b7a7-4c71-b18b-7aa9aa03e79e`, at 2027-01-02T10:41:18.264418+00:00

Response body:

```json
{
  "firstname": "qa-guest-7b2448e2",
  "lastname": "Lovelace",
  "totalprice": 99,
  "depositpaid": false,
  "bookingdates": {
    "checkin": "2027-01-16",
    "checkout": "2027-01-19"
  },
  "additionalneeds": "None"
}
```

## 4. GET https://restful-booker.herokuapp.com/booking/185 → 200 (9 ms)

Target `restful-booker`, correlation ID `fda9e123-cb6e-4f34-894d-adb6ee862c0c`, at 2027-01-02T10:41:18.273720+00:00

Response body:

```json
{
  "firstname": "qa-guest-7b2448e2",
  "lastname": "Lovelace",
  "totalprice": 99,
  "depositpaid": false,
  "bookingdates": {
    "checkin": "2027-01-16",
    "checkout": "2027-01-19"
  },
  "additionalneeds": "None"
}
```

## 5. DELETE https://restful-booker.herokuapp.com/booking/185 → 201 (8 ms)

Target `restful-booker`, correlation ID `41ad7a60-aa57-4aa9-a567-0f6b266b2294`, at 2027-01-02T10:41:18.282743+00:00

Response body:

```text
Created
```

## 6. GET https://restful-booker.herokuapp.com/booking/185 → 404 (8 ms)

Target `restful-booker`, correlation ID `f5f7d29e-9580-4cae-8243-e5be35d4af3b`, at 2027-01-02T10:41:18.291430+00:00

Response body:

```text
Not Found
```

