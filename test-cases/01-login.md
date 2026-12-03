# Login

Password for these users is `secret_sauce` unless a step says otherwise. Start each case at https://www.saucedemo.com/ with a fresh page.

## TC-LOGIN-01 — Valid user reaches the product list

- Priority: High
- Preconditions: Logged out
- Steps:
  1. Enter `standard_user` in the username field.
  2. Enter `secret_sauce` in the password field.
  3. Click Login.
- Expected: The URL contains `inventory.html`. At least one product title is visible. No error banner is shown.

## TC-LOGIN-02 — Locked user is rejected

- Priority: High
- Preconditions: Logged out
- Steps:
  1. Enter `locked_out_user`.
  2. Enter `secret_sauce`.
  3. Click Login.
- Expected: The user stays on the login page. An error is shown that says the user has been locked out.

## TC-LOGIN-03 — Blank password is rejected

- Priority: High
- Preconditions: Logged out
- Steps:
  1. Enter `standard_user`.
  2. Leave password empty.
  3. Click Login.
- Expected: The user stays on the login page. The error says the password is required.

## TC-LOGIN-04 — Blank username is rejected

- Priority: Medium
- Preconditions: Logged out
- Steps:
  1. Leave username empty.
  2. Enter `secret_sauce`.
  3. Click Login.
- Expected: The user stays on the login page. The error says the username is required.

## TC-LOGIN-05 — Wrong password is rejected

- Priority: High
- Preconditions: Logged out
- Steps:
  1. Enter `standard_user`.
  2. Enter `not-the-password`.
  3. Click Login.
- Expected: The user stays on the login page. The error says the username and password do not match.
