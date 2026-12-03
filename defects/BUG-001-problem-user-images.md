# BUG-001 — Product images do not load for problem_user

Practice defect on the public SauceDemo site. The site provides `problem_user` so testers can file this kind of bug. This is not a defect from a client project.

| Field | Value |
| --- | --- |
| Id | BUG-001 |
| Title | Product images do not load for problem_user |
| Severity | Minor |
| Priority | Low |
| Environment | Chrome, https://www.saucedemo.com/ |
| Build | Public demo, checked as part of this suite |

## Steps

1. Open https://www.saucedemo.com/.
2. Log in as `problem_user` / `secret_sauce`.
3. Wait until the product list is shown.
4. Look at the product images.

## Expected

Each product shows its own image, the same way `standard_user` does.

## Actual

Image requests fail. The tiles show a broken image instead of the product photo. Titles and prices still render, and add-to-cart still works.

## Notes

Retest with `standard_user` on the same browser. Images load for that user, so the failure is tied to `problem_user`, not to the network.
