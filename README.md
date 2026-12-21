# E-Commerce Testing Portfolio

A personal QA project: I planned and ran functional tests on a demo online shop – the web UI on [SauceDemo](https://www.saucedemo.com) and the backend on [FakeStore API](https://fakestoreapi.com) – and reported the bugs I found.

## What's inside

| File | Content |
|---|---|
| [`manual-testing/Test-Plan.docx`](manual-testing/Test-Plan.docx) | Test plan: scope, out-of-scope, approach, environment, schedule, risks |
| [`manual-testing/UI_Test_Cases_SauceDemo.xlsx`](manual-testing/UI_Test_Cases_SauceDemo.xlsx) | **36 UI test cases** across Login, Product Listing, Cart, Checkout and Logout |
| [`manual-testing/API_Test_Cases_FakeStore.xlsx`](manual-testing/API_Test_Cases_FakeStore.xlsx) | **19 API test cases** for the Auth, Products and Carts endpoints |
| [`api-testing/E-Commerce API.postman_collection.json`](api-testing/) | Postman collection for the same endpoints; key requests include test scripts that check the response |
| [`manual-testing/Jira Dashboard.png`](manual-testing/Jira%20Dashboard.png) | Jira dashboard of the bugs I reported (ECTP-1 … ECTP-5) |

Every test case has an ID, scenario, pre-conditions, steps, test data, expected result, priority, actual result, status and a bug ID when it failed.

## Highlights

- **Positive and negative cases:** valid and invalid logins, empty fields, locked-out user, non-existent IDs, wrong data types, negative prices.
- **Boundary values and equivalence partitioning** for inputs such as product IDs (valid, non-existent, wrong format).
- **Security-minded checks:** the browser Back button and direct URLs must not reopen pages after logout.
- **5 UI bugs reported in Jira**, for example the Z→A sort not sorting products and checkout writing the last name into the first-name field.
- **API findings:** the API accepts requests that should be rejected, e.g. it creates a cart with an empty product list (201 instead of 400).

## Tools

Jira · Postman · Excel

## How to use

1. Open the `.xlsx` files in Excel or Google Sheets to read the test cases and results.
2. Import the Postman collection and environment from `api-testing/`, then run the collection against `https://fakestoreapi.com`.
