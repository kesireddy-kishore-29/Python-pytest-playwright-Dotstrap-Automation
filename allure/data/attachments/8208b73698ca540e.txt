# API transcript

## 1. POST https://restful-booker.herokuapp.com/booking → 200 (35 ms)

Target `restful-booker`, correlation ID `bd9d0249-2d70-4b72-bfe4-9694edbae07f`, at 2027-01-02T10:41:18.221194+00:00

Request body:

```json
{
  "firstname": "qa-keep-b8e48203",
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
  "bookingid": 186,
  "booking": {
    "firstname": "qa-keep-b8e48203",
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

## 2. PUT https://restful-booker.herokuapp.com/booking/186 → 403 (8 ms)

Target `restful-booker`, correlation ID `f417b536-8a67-49f7-a65a-969eaeb15004`, at 2027-01-02T10:41:18.256903+00:00

Request body:

```json
{
  "firstname": "qa-changed-c82f212d",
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

## 3. GET https://restful-booker.herokuapp.com/booking/186 → 200 (8 ms)

Target `restful-booker`, correlation ID `1b7eb9c3-6bfd-4d92-bdc2-711a793c08fc`, at 2027-01-02T10:41:18.264970+00:00

Response body:

```json
{
  "firstname": "qa-keep-b8e48203",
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

## 4. GET https://restful-booker.herokuapp.com/booking/186 → 200 (8 ms)

Target `restful-booker`, correlation ID `0479a9c0-6845-40bf-814e-b0ae6cf8ff85`, at 2027-01-02T10:41:18.274034+00:00

Response body:

```json
{
  "firstname": "qa-keep-b8e48203",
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

## 5. DELETE https://restful-booker.herokuapp.com/booking/186 → 201 (8 ms)

Target `restful-booker`, correlation ID `0f2f7389-2960-49dc-b506-25f82a2868e8`, at 2027-01-02T10:41:18.281798+00:00

Response body:

```text
Created
```

## 6. GET https://restful-booker.herokuapp.com/booking/186 → 404 (8 ms)

Target `restful-booker`, correlation ID `ade47ef0-f274-471a-a287-dfb429eb2d5b`, at 2027-01-02T10:41:18.289404+00:00

Response body:

```text
Not Found
```

