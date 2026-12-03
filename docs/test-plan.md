# Test plan — SauceDemo functional UI

## Application

Public demo: https://www.saucedemo.com/

A small shop with login, a product list, a cart, and a three-step checkout. The site publishes several users so testers can practice happy paths and known failures.

## Scope

In scope:

- Login with a valid user, a locked user, a blank field, and a wrong password
- Product list loads after login
- Sort control is present and can be changed
- Add and remove one product, and the cart badge
- Cart contents and return to the product list
- Checkout happy path and missing required fields

Out of scope:

- Visual pixel comparison
- Performance timings
- Mobile app builds (the demo is a website)
- Payment provider certification (checkout ends on a confirmation page)

## Environment

| Item | Value |
| --- | --- |
| URL | https://www.saucedemo.com/ |
| Browser | Chrome, current stable |
| Data | Users in `test-data/users.md` |
| Account setup | None. Each user is built into the site |

## Entry

- The site opens and the login form is visible
- Test data in this repo is available

## Exit

- Every High case has been executed, or a blocked reason is written on the case
- Failures have a defect id
- Checkout happy path and locked-user login are included in that run

## Risks to try first

- Locked account still gets a clear error
- Cart count stays correct after add and remove
- Checkout will not continue when first name or postal code is empty
- `problem_user` is a seeded broken account; see `defects/BUG-001-problem-user-images.md`
