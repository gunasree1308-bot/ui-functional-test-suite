# Inventory and cart

Log in as `standard_user` / `secret_sauce` before each case. Start from the product list unless the steps say otherwise.

## TC-INV-01 — Products are listed after login

- Priority: High
- Steps:
  1. Complete a valid login.
  2. Read the product list.
- Expected: More than one product is shown. Each visible product has a title, a price, and an Add to cart button.

## TC-INV-02 — Sort control changes order

- Priority: Medium
- Steps:
  1. Note the first product title.
  2. Open the sort dropdown and choose Name (Z to A).
  3. Read the first product title again.
- Expected: The first title is different from the Name (A to Z) order. The page does not reload to the login screen.

## TC-INV-03 — Adding one item updates the badge

- Priority: High
- Steps:
  1. Click Add to cart on Sauce Labs Backpack.
  2. Read the cart badge.
- Expected: The badge shows 1. The button label for that product changes to Remove.

## TC-INV-04 — Removing the item clears the badge

- Priority: High
- Preconditions: Sauce Labs Backpack is already in the cart (TC-INV-03).
- Steps:
  1. Click Remove on Sauce Labs Backpack.
  2. Look at the cart icon.
- Expected: The badge is gone. The button label is Add to cart again.

## TC-CART-01 — Cart lists the added item

- Priority: High
- Preconditions: Sauce Labs Backpack was added.
- Steps:
  1. Click the cart icon.
- Expected: The cart page lists Sauce Labs Backpack once, with a price and a Remove control.

## TC-CART-02 — Continue shopping returns to the list

- Priority: Low
- Preconditions: Cart page is open and contains Sauce Labs Backpack.
- Steps:
  1. Click Continue Shopping.
- Expected: The product list is shown again. The cart badge still shows 1.
