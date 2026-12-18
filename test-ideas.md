# TechShop API test ideas

Source: `swagger.json` (TechShop API 1.0.0, `http://localhost:3000`).
Authentication, where required, is `Authorization: Bearer <JWT>` from `POST /auth/login`.

## GET /products

Authentication: none.

Happy path:
- Request the product list with no query parameters and expect 200 with an array of products (id, name, description, price, category, stock, inStock).

Negative tests:
- Filter with `category` set to a value outside the documented set (`computers`, `audio`, `accessories`, `peripherals`) and expect an empty list or a client error.
- Send a malformed query, such as `category` repeated or an unexpected parameter type, and confirm the API still returns a defined response rather than a server error.

## GET /products/{id}

Authentication: none.

Happy path:
- Request a known product id and expect 200 with that product object.

Negative tests:
- Request an id that does not exist and expect 404.
- Request a non-integer id, such as `abc`, and expect a client error rather than 200.

## GET /orders

Authentication: bearer JWT required.

Happy path:
- Call with a valid token and expect 200 with an array of the current user's orders.

Negative tests:
- Omit the Authorization header and expect 401.
- Send an invalid or expired token and expect 401.

## POST /orders

Authentication: bearer JWT required.

Happy path:
- With a valid token, send `items` (at least one `productId` and `quantity` >= 1), `shipping` (`firstName`, `lastName`, `email`, 10-digit `phone`), and `payment` (16-digit `cardNumber`, future `expiryDate` as `MM/YY`, 3-digit `cvv`) and expect 201 with an order (id, userId, items, shipping, payment last4 and expiry, total, status, createdAt).

Negative tests:
- Omit the token, or send an invalid token, and expect 401.
- Omit a required field (`items`, `shipping`, or `payment`), send an empty `items` array, use `quantity` below 1, use a phone that is not 10 digits, a card number that is not 16 digits, a CVV that is not 3 digits, or an expiry date in the past or not in `MM/YY` form, and expect 400.

## GET /cart

Authentication: bearer JWT required.

Happy path:
- Call with a valid token and expect 200 with `items` and `total`.

Negative tests:
- Omit the Authorization header and expect 401.
- Send a malformed bearer token and expect 401.

## POST /cart

Authentication: bearer JWT required.

Happy path:
- With a valid token, send an existing `productId` and `quantity` >= 1 and expect 201.

Negative tests:
- Omit the token, or send an invalid token, and expect 401.
- Omit `productId` or `quantity`, or send `quantity` below 1, and expect 400.
- Send a `productId` that does not exist and expect 404.

## PUT /cart/{itemId}

Authentication: bearer JWT required.

Happy path:
- With a valid token, update an existing cart item to a new `quantity` >= 1 and expect 200.

Negative tests:
- Omit the token, or send an invalid token, and expect 401.
- Send a missing `quantity` or a `quantity` below 1 and expect 400.
- Use an `itemId` that is not in the current user's cart and expect 404.

## DELETE /cart/{itemId}

Authentication: bearer JWT required.

Happy path:
- With a valid token, delete an existing cart item and expect 200.

Negative tests:
- Omit the token, or send an invalid token, and expect 401.
- Delete an `itemId` that does not exist and expect 404.

## POST /auth/login

Authentication: none. This endpoint issues the JWT used by the other protected routes.

Happy path:
- Send a valid `email` and `password` and expect 200 with `token` and `user` (id, email, name).

Negative tests:
- Omit `email` or `password` and expect 400.
- Send a known email with the wrong password, or an unknown email, and expect 401.
