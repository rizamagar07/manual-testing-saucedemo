# SauceDemo Manual Testing

Manual testing project on [SauceDemo](https://www.saucedemo.com), a sample e-commerce web app. I tested login, products, cart and checkout using `standard_user` and `problem_user`, then documented the results as a test plan, test cases and bug reports.

## Scope
- **In scope:** login/logout, product listing and sorting, cart, checkout, basic UI checks
- **Out of scope:** performance, security, automation, mobile and API testing

## Environment
- Google Chrome 158.0.8127.108 (64-bit)
- Windows 11 Version 26H2
- Test users: `standard_user`, `locked_out_user`, `problem_user`

## Files
| File | Description |
|---|---|
| `Test_Plan.pdf` | Objective, scope, approach, environment, entry/exit criteria |
| `SauceDemo_Test_Cases_and_Bugs.xlsx` | Tabs: Test_Cases, Bug_Report, Summary |
| `ss/` | Screenshots of the bugs found |

## Summary
| Item | Count |
|---|---|
| Test cases executed | 43 |
| Passed | 36 |
| Failed | 7 |
| Bugs reported | 7 (2 High, 5 Medium) |

## Key Findings
- **BUG_03 (High):** Add to cart does not work for 3 of 6 products for `problem_user`.
- **BUG_06 (High):** Text typed in the Last Name field goes into the First Name field for `problem_user`, which blocks checkout.
- **BUG_07 (Medium):** An order can be completed with an empty cart ($0.00 total). This was found through exploratory testing, outside the planned test cases.

## What I practiced
Writing a test plan, designing positive and negative test cases, executing tests, reporting bugs with steps to reproduce, severity and priority, and retesting.