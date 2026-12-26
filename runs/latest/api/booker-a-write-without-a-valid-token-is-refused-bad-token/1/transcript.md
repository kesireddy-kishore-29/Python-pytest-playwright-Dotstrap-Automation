# API transcript

## 1. POST https://restful-booker.herokuapp.com/booking → 200 (16 ms)

Target `restful-booker`, correlation ID `ffa5cce7-e0cc-40e1-9461-abbe3b29cc26`, at 2026-12-26T10:28:03.674533+00:00

Request body:

```json
{
  "firstname": "qa-keep-aa6e5024",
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
  "bookingid": 3742,
  "booking": {
    "firstname": "qa-keep-aa6e5024",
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

## 2. PUT https://restful-booker.herokuapp.com/booking/3742 → 403 (3 ms)

Target `restful-booker`, correlation ID `fd78e922-210a-4c1d-aa84-7241eef6d069`, at 2026-12-26T10:28:03.691147+00:00

Request body:

```json
{
  "firstname": "qa-changed-c1881d7b",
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

## 3. GET https://restful-booker.herokuapp.com/booking/3742 → 200 (3 ms)

Target `restful-booker`, correlation ID `0985f9c9-0863-4925-a533-2fe402e31321`, at 2026-12-26T10:28:03.694394+00:00

Response body:

```json
{
  "firstname": "qa-keep-aa6e5024",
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

## 4. GET https://restful-booker.herokuapp.com/booking/3742 → 200 (3 ms)

Target `restful-booker`, correlation ID `bce4b04a-87d5-4813-ba11-7d0df9bd9a1f`, at 2026-12-26T10:28:03.698231+00:00

Response body:

```json
{
  "firstname": "qa-keep-aa6e5024",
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

## 5. DELETE https://restful-booker.herokuapp.com/booking/3742 → 201 (3 ms)

Target `restful-booker`, correlation ID `9e76019c-f3ef-4152-8ba5-ed43b72d9ec1`, at 2026-12-26T10:28:03.701491+00:00

Response body:

```text
Created
```

## 6. GET https://restful-booker.herokuapp.com/booking/3742 → 404 (3 ms)

Target `restful-booker`, correlation ID `1ebde079-6546-4bfb-aa09-932eaf5adc93`, at 2026-12-26T10:28:03.705045+00:00

Response body:

```text
Not Found
```

