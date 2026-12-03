# Issue drafts for Pools A and B

These drafts are prepared for review. They have **not** been submitted to GitHub. Attach the matching redacted/local evidence file if you decide to create the issues. The Pool B finding came from the login request used to obtain a token for Pool B; it is a related setup/API finding, not a defect in `GET /api/cart` itself.

---

## Pool A — SQL injection in product search returns the full catalog

**Suggested title:** `Pool A: SQL injection in product search returns all products`

### Description

I tested the product-search endpoint with a SQL metacharacter payload. The search input appears to be inserted into the SQL statement, so the injected condition returns the entire product catalog instead of treating the input as a search string.

### Endpoint

`GET /api/products?search=%27%20OR%201%3D1%20--`

Decoded `search` value: `' OR 1=1 --`

### Steps to reproduce

1. Start the seeded EShop server locally.
2. Send the GET request above from Postman.
3. Inspect the status and response body.

### Expected result

The search value is handled as data, not executable SQL. This payload should not bypass the search condition or return every product.

### Actual result

The server responds with `200 OK` and all five seeded products. I reproduced this locally. The implementation in `backend/server.js` constructs the query by interpolating `searchQuery` into a `LIKE` expression.

### Suggested severity

High — unauthenticated input can change the meaning of a database query. The observed payload is read-only and was run against the local seeded instance.

### Evidence

Attach `evidence/Pool-A-SQL-Injection.jpg`.

---

## Pool B setup — login response exposes the stored password

**Suggested title:** `Related auth finding: POST /api/login returns the user's password`

### Scope note

I noticed this while obtaining a bearer token to test `GET /api/cart`. It is a finding in the supporting login endpoint, not a failure of the selected cart endpoint. I am recording it separately so the Pool B result is not misrepresented.

### Endpoint

`POST /api/login`

### Steps to reproduce

1. Send valid seeded user credentials to `/api/login` in the local SUT.
2. Inspect the returned JSON `user` object.

### Expected result

The response may return the token and safe user fields, but must omit the password field and any other authentication secrets.

### Actual result

The response returns `user.password` alongside the token. In the local seed data this value is readable plaintext. The source also compares the submitted password directly with the database field. I captured the response and redacted both the token and password in the attached evidence.

### Suggested severity

High — a successful login response discloses the account password to the client and to any response logger or collection export that records the body.

### Evidence

Attach `evidence/Pool-B-Login-Password-Redacted.png`. The token and password values are covered in the image.
