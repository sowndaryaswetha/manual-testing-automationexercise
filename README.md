# Manual Testing: automationexercise.com

Manual testing of the practice e-commerce site https://automationexercise.com. This project shows how I plan tests, write test cases and report bugs with clear steps and screenshots.

## Summary

| | |
|---|---|
| **Browser** | Chrome (desktop and mobile view) |
| **Areas tested** | Signup, Login, Products, Cart, Checkout, Contact Us |
| **Test cases written** | 82 (Signup 26, Login 14, Products 42) |
| **Bugs found** | 20 (High 1, Medium 8, Low 11) |

## Key findings

1. **High:** A negative quantity (-999) is accepted and the cart shows a negative quantity and total
2. **Medium:** A search with no match shows a blank page with no "no results found" message
3. **Medium:** Kids > Dress category also lists shorts and tops
4. **Medium:** The Contact Us form submits with only the email filled
5. **Medium:** Quantity 0 is accepted and the item is added to the cart

## Files

| File | What it has |
|---|---|
| [Bug_Log.md](Bug_Log.md) | All 20 bugs with steps to reproduce, expected and actual result, severity and screenshot links |
| Bug_Log.csv | Same bug list as a CSV file |
| Test_Cases.csv | 82 test cases with expected result and Pass/Fail |
| Test_Plan.csv | Areas tested with notes |
| Summary.csv | Bug and test case counts |

## How I tested

- Planned the areas to test and wrote the test cases first (Test Plan)
- Tested each feature with valid, invalid, empty, very long and special inputs
- Checked the browser back button, mobile view (Chrome DevTools) and page layout
- Rated each bug as High, Medium or Low and added a screenshot
- Recorded passed tests too, not only failures

## Tools

Chrome DevTools, Google Sheets and Excel, Google Drive (screenshots)

## Scope

Tested on Chrome only. Other browsers and security or load testing were not covered.

## About me

Manual tester and technical writer.
- LinkedIn: https://www.linkedin.com/in/sowndarya-swetha-jj-6373b02b8/
- Email: swethavenkatesh1128@gmail.com
