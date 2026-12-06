# Functional Test Cases

## 1. Document Information

| Information | Details |
| --- | --- |
| Project | Computer Shop Management System |
| Portfolio | Le Nguyen Minh Anh |
| University | FPT University |
| Course | PRJ301 |
| Version | 1.0 |
| Document type | Retrospective functional test design |
| Execution status | Not Run |

## 2. Purpose and scope

This document specifies functional tests for the 23 user stories and 50 acceptance criteria defined in the requirements folder. It includes positive and negative scenarios and one additional exploratory authorization test. The cases are proposed test designs, not historical test execution records.

## 3. Test environment and data

- Use an authorized local test deployment with a separate test database and synthetic accounts, products, orders and payment configuration.
- Do not use live customer information, real payment accounts or production credentials. Do not make real payments.
- Seed each case independently or restore fixtures after execution, especially inventory and order status tests.
- A semicolon separates sequential test steps. For AC-06, run both negative variants and record their results individually.
- For validations that cannot be reached through the UI, use an authorized local test harness to verify server-side behavior.
- Record actual results, evidence and defects only after execution. A case is Pass only if every expected result is met; otherwise record Fail or Blocked as appropriate.

## 4. Functional test cases

### 4.1 Account Management

| Test Case ID | AC ID | Test Scenario | Preconditions | Test Steps | Test Data | Expected Result | Actual Result | Status |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| TC-01 | AC-01 | Registration success | Guest; username unused | Open registration; enter valid details; submit | Unique username, matching passwords | Active CUSTOMER account is created. | — | Not Run |
| TC-02 | AC-02 | Missing registration field | Guest | Open registration; leave username empty; submit | Empty username | Registration is rejected; no account is created. | — | Not Run |
| TC-03 | AC-03 | Duplicate username | Existing test account | Register with existing username; submit | Existing username | Duplicate username error; no duplicate account. | — | Not Run |
| TC-04 | AC-04 | Password mismatch | Guest; username unused | Enter registration details with different confirmation; submit | Two different passwords | Registration rejected; no account created. | — | Not Run |
| TC-05 | AC-05 | Valid login | Active test account exists | Open login; enter valid credentials; submit | Valid synthetic credentials | User authenticated and redirected according to role. | — | Not Run |
| TC-06 | AC-06 | Invalid or inactive login | Active and inactive test accounts exist | Try incorrect password; repeat with correct credentials of inactive account | Wrong password; inactive account | Both attempts rejected; no authenticated session. | — | Not Run |
| TC-07 | AC-07 | Logout | Authenticated user | Select logout; reopen a protected page | Authenticated session | Session ends; protected page no longer accessible. | — | Not Run |
| TC-08 | AC-08 | Update profile | Authenticated customer | Open profile; edit name; save; reopen profile | New synthetic display name | Updated information is persisted. | — | Not Run |

### 4.2 Product Browsing

| Test Case ID | AC ID | Test Scenario | Preconditions | Test Steps | Test Data | Expected Result | Actual Result | Status |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| TC-09 | AC-09 | Browse products | Public catalog contains active products | As guest, open shop | Active test products | Available products displayed. | — | Not Run |
| TC-10 | AC-10 | View product details | Active product exists | Open shop; select product | Existing product ID | Correct product details displayed. | — | Not Run |
| TC-11 | AC-11 | Invalid product details | Guest | Request details of a nonexistent product in test environment | Nonexistent ID | Error handling and redirect to shop. | — | Not Run |

### 4.3 Shopping Cart

| Test Case ID | AC ID | Test Scenario | Preconditions | Test Steps | Test Data | Expected Result | Actual Result | Status |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| TC-12 | AC-12 | Add in-stock item | Guest; empty cart; product stock 5 | Open product; add to cart; view cart | Quantity 1 | Product appears in cart with correct quantity. | — | Not Run |
| TC-13 | AC-13 | Add out-of-stock item | Guest; product stock 0 | Attempt add to cart; inspect cart | Quantity 1 | Item is not added; action rejected. | — | Not Run |
| TC-14 | AC-14 | Increase cart quantity | Cart quantity 2; product stock 5 | Open cart; increase once | 2 to 3 | Quantity becomes 3; total reflects quantity. | — | Not Run |
| TC-15 | AC-15 | Increase beyond stock | Cart quantity 5; stock 5 | Increase once | 5 to 6 | Increase rejected; quantity remains 5. | — | Not Run |
| TC-16 | AC-16 | Decrease quantity | Cart quantity 3 | Decrease once | 3 to 2 | Quantity becomes 2; total updated. | — | Not Run |
| TC-17 | AC-17 | Remove cart item | Cart has one item | Remove item; inspect cart | Existing cart item | Item removed; total recalculated. | — | Not Run |

### 4.4 Order Management

| Test Case ID | AC ID | Test Scenario | Preconditions | Test Steps | Test Data | Expected Result | Actual Result | Status |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| TC-18 | AC-18 | Place valid order | Customer logged in; cart quantity 2; stock 5 | Open checkout; complete delivery form; submit; inspect order and stock | Synthetic name, phone, email, address; quantity 2 | PENDING order and items created; stock remains 5; cart cleared on success. | — | Not Run |
| TC-19 | AC-19 | Guest checkout | Guest with nonempty cart | Attempt checkout | Cart quantity 1 | Customer login required; no order created. | — | Not Run |
| TC-20 | AC-20 | Empty cart checkout | Customer logged in; empty cart | Request checkout | Empty cart | Checkout rejected; no order created. | — | Not Run |
| TC-21 | AC-21 | Missing delivery information | Customer logged in; valid cart | Leave email empty; submit checkout | Empty email | Validation error; no order created. | — | Not Run |
| TC-22 | AC-22 | Insufficient checkout stock | Customer cart quantity 7; stock changed to 5 after cart setup | Submit checkout | Quantity 7; stock 5 | Order creation rejected; stock unchanged. | — | Not Run |
| TC-23 | AC-23 | Display payment QR | Customer with successfully created test order | Open payment page after order creation | Own order ID; synthetic payment configuration | QR information displayed for order; no claim of payment confirmation. | — | Not Run |
| TC-24 | AC-24 | View own order history | Customer with two own orders | Open order history | Two test orders | Own orders and their details displayed. | — | Not Run |
| TC-25 | AC-25 | Other customer order details | Two customer accounts; order belongs to customer B | As customer A, request B's order details in authorized test environment | Customer B order ID | Access denied or redirected; no other customer's details disclosed. | — | Not Run |
| TC-26 | AC-26 | Staff order list | Staff logged in; test orders exist | Open order management | Seeded test orders | Orders displayed to authorized staff. | — | Not Run |
| TC-27 | AC-27 | Approve valid order | Staff; PENDING order quantity 3; stock 10 | Approve order; reopen order; check stock | Quantity 3; stock 10 | Status APPROVED; stock becomes 7. | — | Not Run |
| TC-28 | AC-28 | Approve with insufficient stock | Staff; PENDING order quantity 6; stock 4 | Approve order; inspect order and inventory | Quantity 6; stock 4 | Approval rejected; status PENDING and stock unchanged. | — | Not Run |
| TC-29 | AC-29 | Approve non-pending order | Staff; APPROVED test order | Attempt approval again; inspect stock | APPROVED order ID | Approval rejected; stock not reduced again. | — | Not Run |
| TC-30 | AC-30 | Cancel pending order | Staff; PENDING order | Cancel order; reopen order | PENDING order ID | Status CANCELLED; stock unchanged. | — | Not Run |
| TC-31 | AC-31 | Cancel non-pending order | Staff; APPROVED test order | Attempt cancellation; reopen order | APPROVED order ID | Cancellation rejected; status and stock unchanged. | — | Not Run |

### 4.5 Product and Inventory Management

| Test Case ID | AC ID | Test Scenario | Preconditions | Test Steps | Test Data | Expected Result | Actual Result | Status |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| TC-32 | AC-32 | Create product | Staff; valid category exists | Open create product; enter valid details; save | Synthetic product, price 500000 VND, stock 10 | Product saved and visible in management list. | — | Not Run |
| TC-33 | AC-33 | Update product | Staff; product exists | Edit product name and price; save; reopen | New name; price 550000 VND | Updated product data persisted. | — | Not Run |
| TC-34 | AC-34 | Create category | Staff | Open category creation; enter valid name; save | Unique test category name | Category saved and listed. | — | Not Run |
| TC-35 | AC-35 | Update category | Staff; category exists | Edit category name; save; reopen | New category name | Updated category data persisted. | — | Not Run |
| TC-36 | AC-36 | Inventory reduction | Staff; independent PENDING order with 3 units; stock 10 | Approve once; inspect product stock and order | Quantity 3; stock 10 | Stock becomes 7; order APPROVED. | — | Not Run |
| TC-37 | AC-37 | Cancellation stock impact | Staff; independent PENDING order with 3 units; stock 10 | Cancel; inspect product stock | Quantity 3; stock 10 | Stock remains 10; order CANCELLED. | — | Not Run |

### 4.6 Wishlist and Reviews

| Test Case ID | AC ID | Test Scenario | Preconditions | Test Steps | Test Data | Expected Result | Actual Result | Status |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| TC-38 | AC-38 | Add wishlist item | Customer; product exists; no active wishlist entry | Add product; open wishlist | Existing product ID | One active entry displayed. | — | Not Run |
| TC-39 | AC-39 | Duplicate wishlist item | Customer; active entry exists | Add same product again; inspect wishlist | Same product ID | No duplicate active entry created. | — | Not Run |
| TC-40 | AC-40 | Remove wishlist item | Customer; active entry exists | Remove item; reopen wishlist | Own wishlist entry | Item no longer appears in active wishlist. | — | Not Run |
| TC-41 | AC-41 | Eligible product review | Customer; approved order contains product; no active review | Submit valid review; view product details | Rating 5; synthetic comment | Review saved and visible where applicable. | — | Not Run |
| TC-42 | AC-42 | Review without approved purchase | Customer; no approved order for product | Attempt review through permitted test interface | Rating 4; unpurchased product | Review rejected; no review saved. | — | Not Run |
| TC-43 | AC-43 | Invalid rating | Eligible customer; no active review | Submit invalid rating in controlled test environment | Rating 6 | Rating rejected; no review saved. | — | Not Run |
| TC-44 | AC-44 | Duplicate review | Customer; active review exists | Attempt second review for same product | Rating 4; same product ID | Second active review rejected. | — | Not Run |
| TC-45 | AC-45 | View review management | Staff; test reviews exist | Open review management | Seeded test reviews | Reviews displayed to authorized staff. | — | Not Run |

### 4.7 User Administration

| Test Case ID | AC ID | Test Scenario | Preconditions | Test Steps | Test Data | Expected Result | Actual Result | Status |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| TC-46 | AC-46 | View user accounts | Administrator authenticated | Open account management | Synthetic user accounts | Account management list displayed. | — | Not Run |
| TC-47 | AC-47 | Create user account | Administrator; username unused | Open create account; enter valid account details; save | Unique username; valid role and synthetic password | Account saved with specified valid details. | — | Not Run |
| TC-48 | AC-48 | Customer denied staff function | Customer authenticated | Attempt to open staff product management in local test deployment | Customer role | Access prevented; no staff data or changes. | — | Not Run |
| TC-49 | AC-49 | Staff denied admin function | Staff authenticated | Attempt to open administrator account management | Staff role | Access prevented; no admin account data or changes. | — | Not Run |
| TC-50 | AC-50 | Guest denied protected customer function | Guest | Attempt to open personal order history | No authenticated session | Login required or access denied. | — | Not Run |

### 4.8 Additional Exploratory Authorization Test

| Test Case ID | AC ID | Test Scenario | Preconditions | Test Steps | Test Data | Expected Result | Actual Result | Status |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| TC-51 | N/A (exploratory; BR-11) | Payment QR order ownership (exploratory) | Two synthetic customer accounts; B has a test order | As A, attempt to open the payment information for B's order in an authorized local test deployment | B's synthetic order ID | Access should be denied; no other customer's order information disclosed. | — | Not Run |

## 5. Test design coverage

| Module | Acceptance criteria | Planned cases |
| --- | --- | ---: |
| Account Management | AC-01 to AC-08 | 8 |
| Product Browsing | AC-09 to AC-11 | 3 |
| Shopping Cart | AC-12 to AC-17 | 6 |
| Order Management | AC-18 to AC-31 | 14 |
| Product and Inventory Management | AC-32 to AC-37 | 6 |
| Wishlist and Reviews | AC-38 to AC-45 | 8 |
| User Administration | AC-46 to AC-50 | 5 |
| Exploratory Authorization | BR-11 (additional) | 1 |
| Total | 50 acceptance criteria | 51 |

All 50 acceptance criteria have a planned test mapping. This is test design coverage, not execution coverage or a pass rate.

## 6. Execution summary

| Status | Count |
| --- | ---: |
| Not Run | 51 |
| Pass | 0 |
| Fail | 0 |
| Blocked | 0 |
| Total | 51 |

## 7. Source review and limitations

The test scenarios were derived from the existing requirements documents and reviewed application components, including AccountController.java, AccountDAO.java, ProductController.java, CategoryController.java, OrderController.java, OrderDAO.java, WishlistController.java, ReviewController.java and AuthorizationFilter.java.

TC-51 is an additional proposed security regression test. Static review of the payment QR action in OrderController.java showed an order lookup by ID without an explicit ownership check in that action. This is a potential authorization gap, not a verified exploit or executed test result. It differs from TC-25, which tests the personal order-detail workflow. Payment QR display is not evidence of successful payment.

The application and database have not been independently executed during this portfolio preparation. Actual results, pass/fail status and defect evidence remain unrecorded. Some expected outcomes require further verification, including error messages and access restrictions.

## 8. Related documents

- [Business Requirements](../01-Requirements/Business-Requirements.md)
- [Business Rules](../01-Requirements/Business-Rules.md)
- [User Stories](../01-Requirements/User-Stories.md)
- [Acceptance Criteria](../01-Requirements/Acceptance-Criteria.md)
- [System Diagrams](../02-Diagrams/README.md)
