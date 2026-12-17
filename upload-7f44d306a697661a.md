# QA Portfolio: Manual Testing of SauceDemo

**Damien Wuterich** · December 16, 2026

**17** test cases run · **15** passed · **2** failed · **7** defects logged in Jira

## About this project

A practice manual-testing project on SauceDemo (saucedemo.com), a public demo store that Sauce Labs provides for testing practice. Some of its demo accounts have deliberately planted problems; the goal was to find and report them clearly.

**Environment:** Desktop Chrome on Windows, and Chrome on iPhone. Tested December 16, 2026.

## Scope

- Login, including error messages and locked-out access
- Product sorting and product pages
- Cart: add and remove items
- Checkout: required fields, totals and tax, cancel
- Logout and access after logout
- Special demo accounts: problem_user and performance_glitch_user

## Approach

1. Each test case had written steps and an expected result before it was run.
2. Ran every case by hand and recorded Pass or Fail with the actual result.
3. Repeated key flows as problem_user and compared them with standard_user.
4. Logged each defect in Jira with steps to reproduce, expected vs. actual result, priority and a screenshot.

## Test cases

| ID | Area | Test | Expected | Result | Actual |
|---|---|---|---|---|---|
| TC-01 | Login | Log in as standard_user with the correct password | Products page opens | Pass | Products page opened. |
| TC-02 | Login | Log in as standard_user with a wrong password | Error message; stays on login page | Pass* | Error shown and stayed on login page, but the error text is cut off at top and bottom (KAN-6). |
| TC-03 | Login | Click Login with both fields empty | "Username is required" error | Pass | Error shown as expected. |
| TC-04 | Login | Enter a username, leave password empty | "Password is required" error | Pass | Error shown as expected. |
| TC-05 | Login | Log in as locked_out_user | Locked-out error; no access | Pass | Locked-out error shown; stayed on login page. |
| TC-06 | Login | Open /inventory.html without logging in | Sent back to login with an error | Pass | Returned to login with "You can only access '/inventory.html' when you are logged in." |
| TC-07 | Sorting | Sort by Name (Z to A) | Products listed Z to A | Pass | Products listed Z to A. |
| TC-08 | Sorting | Sort by Price (low to high) | Prices in rising order | Pass | Prices in rising order. |
| TC-09 | Products | Open a product detail page | Name, price and picture match the list | Pass* | Detail page matched. On iPhone Chrome the list picture looks squished (KAN-7). |
| TC-10 | Cart | Add 2 products | Cart badge shows 2; both in cart | Pass | Badge showed 2; both products in cart. |
| TC-11 | Cart | Remove 1 product on the cart page | Badge shows 1; item gone | Pass | Badge showed 1; item removed. |
| TC-12 | Checkout | Leave first name, last name, zip blank one at a time | Matching "required" error each time | Pass | Correct error for each field. |
| TC-13 | Checkout | Complete checkout with 2 items | Item total = sum of prices; tax added; order complete | Pass | $9.99 + $15.99 = $25.98; tax $2.08 (8%); total $28.06; order complete. |
| TC-14 | Checkout | Click Cancel on checkout overview | Back to products; cart kept | Pass | Back on Products; cart kept. |
| TC-15 | Logout | Log out, then press browser Back | Products not shown without logging in | Pass* | Stayed on login page with an error; same clipped error text on desktop (KAN-6). |
| TC-16 | Problem user | Repeat TC-01, TC-07, TC-10, TC-13 as problem_user | Same behavior as standard_user | Fail | Four defects: wrong pictures (KAN-4), sort will not select (KAN-5), item not added to cart (KAN-8), checkout blocked (KAN-9). |
| TC-17 | Performance | Time login as performance_glitch_user vs. standard_user | Similar time to reach Products | Fail | About 4 seconds vs. about 0.1 seconds (KAN-10). |

Pass* = the test passed, but a separate display defect was noticed and logged.

## Defects

| Jira ID | Title | Priority | Found in |
|---|---|---|---|
| [KAN-4](https://damienwuterich.github.io/qa-portfolio/#kan-4) | All product pictures show a dog (problem_user) | High | TC-16 |
| [KAN-5](https://damienwuterich.github.io/qa-portfolio/#kan-5) | Sort dropdown will not select (problem_user) | High | TC-16 |
| [KAN-6](https://damienwuterich.github.io/qa-portfolio/#kan-6) | Login error message text clipped in red banner | Low | TC-02, TC-15 |
| [KAN-7](https://damienwuterich.github.io/qa-portfolio/#kan-7) | Product pictures look squished on Products list (iPhone Chrome) | Low | TC-09 |
| [KAN-8](https://damienwuterich.github.io/qa-portfolio/#kan-8) | Add to cart does nothing for Bolt T-Shirt (problem_user) | High | TC-16 |
| [KAN-9](https://damienwuterich.github.io/qa-portfolio/#kan-9) | Last Name field types into First Name; checkout blocked (problem_user) | High | TC-16 |
| [KAN-10](https://damienwuterich.github.io/qa-portfolio/#kan-10) | Login takes about 4 seconds for performance_glitch_user | Medium | TC-17 |

Each Jira ID links to a screenshot of the ticket.

## Evidence

Screenshots of every defect and Jira ticket are on the live page: https://damienwuterich.github.io/qa-portfolio/

## Tools

Jira (defect tracking), manual testing in Chrome on desktop and iPhone, screenshots for evidence.
