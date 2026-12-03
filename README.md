# UI functional test suite

Manual functional cases for the public demo store [SauceDemo](https://www.saucedemo.com/). The suite is the source list for the Selenium scripts in [selenium-automation-scripts](https://github.com/gunasree1308-bot/selenium-automation-scripts).

This is a portfolio sample. It uses a public practice site, not a client application.

## What is here

| Path | Contents |
| --- | --- |
| `docs/test-plan.md` | Scope, environment, entry and exit |
| `test-cases/` | Login, inventory, cart, and checkout cases |
| `test-cases/functional-suite.csv` | Same cases in one sheet for Excel |
| `test-data/users.md` | Usernames shipped with the demo |
| `defects/BUG-001-problem-user-images.md` | Practice defect for the broken product images |

15 cases: 5 login, 4 inventory, 2 cart, 4 checkout.

## How to read a case

Each case has an id, priority, steps, data, and the result a tester should see. Priority is High, Medium, or Low. Cases are written to be executed in a browser. They do not record a fake pass or fail.

## Related repos

- Selenium scripts: https://github.com/gunasree1308-bot/selenium-automation-scripts
- API checks: https://github.com/gunasree1308-bot/api-automation-restassured
- SQL checks: https://github.com/gunasree1308-bot/backend-sql-validation
