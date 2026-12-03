# Checkout

Log in as `standard_user` / `secret_sauce` and add Sauce Labs Backpack before each case. Open the cart.

Customer data for the happy path: first name `Guna`, last name `S`, postal code `560001`.

## TC-CO-01 — Checkout finishes with a confirmation

- Priority: High
- Steps:
  1. Click Checkout.
  2. Enter `Guna`, `S`, and `560001`.
  3. Click Continue.
  4. Check the overview shows Sauce Labs Backpack.
  5. Click Finish.
- Expected: A confirmation heading thanks the shopper for the order. The cart badge is gone.

## TC-CO-02 — Missing first name blocks checkout

- Priority: High
- Steps:
  1. Click Checkout.
  2. Leave first name empty. Enter last name `S` and postal code `560001`.
  3. Click Continue.
- Expected: The overview does not open. The error says the first name is required.

## TC-CO-03 — Missing postal code blocks checkout

- Priority: High
- Steps:
  1. Click Checkout.
  2. Enter first name `Guna` and last name `S`. Leave postal code empty.
  3. Click Continue.
- Expected: The overview does not open. The error says the postal code is required.

## TC-CO-04 — Cancel returns to the cart

- Priority: Medium
- Steps:
  1. Click Checkout.
  2. Click Cancel.
- Expected: The cart is shown again and still lists Sauce Labs Backpack.
