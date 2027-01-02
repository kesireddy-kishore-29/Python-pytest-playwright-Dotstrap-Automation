# API transcript

## 1. POST https://restful-booker.herokuapp.com/booking → 200 (63 ms)

Target `restful-booker`, correlation ID `2a67202b-ab44-4871-b2cf-2f5da109706e`, at 2027-01-02T10:41:18.111917+00:00

Request body:

```json
{
  "firstname": "qa-guest-9cd73725",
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
  "bookingid": 184,
  "booking": {
    "firstname": "qa-guest-9cd73725",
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

## 2. DELETE https://restful-booker.herokuapp.com/booking/184 → 201 (8 ms)

Target `restful-booker`, correlation ID `2e5ec7ae-824a-46eb-81fb-1dbc42cedb15`, at 2027-01-02T10:41:18.175622+00:00

Response body:

```text
Created
```

## 3. GET https://restful-booker.herokuapp.com/booking/184 → 404 (8 ms)

Target `restful-booker`, correlation ID `efe258ad-7461-49e6-9c80-468acfbed35e`, at 2027-01-02T10:41:18.183584+00:00

Response body:

```text
Not Found
```

## 4. GET https://restful-booker.herokuapp.com/booking/184 → 404 (8 ms)

Target `restful-booker`, correlation ID `690e1a62-6929-4a2a-913a-09f8af0e93d8`, at 2027-01-02T10:41:18.191986+00:00

Response body:

```text
Not Found
```

