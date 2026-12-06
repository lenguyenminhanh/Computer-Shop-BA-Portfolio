
# Acceptance Criteria Document

## 1. Document Information

| Information | Details |
| --- | --- |
| Project | Computer Shop Management System |
| Prepared by | Le Nguyen Minh Anh |
| University | FPT University |
| Course | PRJ301 |
| Version | 1.0 |
| Document Type | Retrospective Business Analysis |

## 2. Purpose

This document defines the acceptance criteria for
the user stories of the Computer Shop Management System.

Acceptance criteria describe the conditions that
a feature should satisfy before it can be accepted.

## 3. Acceptance Criteria Format

- Given: The initial condition.
- When: The user performs an action.
- Then: The expected system behavior.

## 4. Acceptance Criteria

### Epic 01 - Account Management

#### US-01 - Account Registration

| ID | Given | When | Then |
| --- | --- | --- | --- |
| AC-01 | A guest provides valid registration information | The guest submits the form | An active CUSTOMER account is created |
| AC-02 | Required registration fields are empty | The guest submits the form | The system rejects the registration |
| AC-03 | The username already exists | The guest submits the form | The system displays a duplicate username error |
| AC-04 | Password confirmation does not match | The guest submits the form | The system rejects the registration |

#### US-02 - Login

| ID | Given | When | Then |
| --- | --- | --- | --- |
| AC-05 | An active account has valid credentials | The user logs in | The user is authenticated and redirected according to their role |
| AC-06 | The credentials are incorrect or the account is inactive | The user logs in | The system rejects the login attempt |

#### US-03 - Logout

| ID | Given | When | Then |
| --- | --- | --- | --- |
| AC-07 | The user is authenticated | The user logs out | The authenticated session ends |

#### US-04 - Update Personal Information

| ID | Given | When | Then |
| --- | --- | --- | --- |
| AC-08 | A customer is authenticated | The customer submits valid profile information | The personal information is updated |

### Epic 02 - Product Browsing

#### US-05 - Browse Products

| ID | Given | When | Then |
| --- | --- | --- | --- |
| AC-09 | Products are available | A visitor opens the shop page | The system displays the available products |

#### US-06 - View Product Details

| ID | Given | When | Then |
| --- | --- | --- | --- |
| AC-10 | A product exists | The visitor selects the product | The system displays its details |
| AC-11 | A product does not exist | The visitor requests its details | The system displays an error and redirects to the shop |

### Epic 03 - Shopping Cart

#### US-07 - Add Product to Cart

| ID | Given | When | Then |
| --- | --- | --- | --- |
| AC-12 | A product exists and is in stock | The visitor adds it to the cart | The product is added successfully |
| AC-13 | A product is out of stock | The visitor attempts to add it | The system rejects the action |

#### US-08 - Update Cart Quantity

| ID | Given | When | Then |
| --- | --- | --- | --- |
| AC-14 | The cart quantity is below available stock | The visitor increases the quantity | The quantity is increased |
| AC-15 | The cart quantity has reached available stock | The visitor attempts to increase it | The system rejects the increase |
| AC-16 | A cart item has a quantity greater than one | The visitor decreases the quantity | The quantity is reduced |

#### US-09 - Remove Cart Item

| ID | Given | When | Then |
| --- | --- | --- | --- |
| AC-17 | A product exists in the cart | The visitor removes it | The product is removed and the cart total is updated |

### Epic 04 - Order Management

#### US-10 - Place Order

| ID | Given | When | Then |
| --- | --- | --- | --- |
| AC-18 | An authenticated customer has a valid cart and delivery information | The customer places an order | A PENDING order is created |
| AC-19 | The visitor is not authenticated | The visitor attempts checkout | The system requests customer login |
| AC-20 | The shopping cart is empty | The customer attempts checkout | The system rejects checkout |
| AC-21 | Required delivery information is missing | The customer submits the order | The system displays a validation error |
| AC-22 | An order quantity exceeds available stock | The customer places an order | The system rejects order creation |

#### US-11 - View Payment QR

| ID | Given | When | Then |
| --- | --- | --- | --- |
| AC-23 | A customer order has been created successfully | The payment page is opened | The system displays payment QR information |

Displaying payment QR information does not confirm
that the payment has been completed.

#### US-12 - View Order History

| ID | Given | When | Then |
| --- | --- | --- | --- |
| AC-24 | A customer has existing orders | The customer opens order history | The customer's orders are displayed |
| AC-25 | An order belongs to another customer | The customer requests its details | Access to the order is rejected |

#### US-13 - View Customer Orders

| ID | Given | When | Then |
| --- | --- | --- | --- |
| AC-26 | An authorized staff member is authenticated | The staff member opens order management | The system displays customer orders |

#### US-14 - Approve Order

| ID | Given | When | Then |
| --- | --- | --- | --- |
| AC-27 | An order is PENDING and sufficient stock exists | Staff approves the order | The order becomes APPROVED and inventory is reduced |
| AC-28 | Available stock is insufficient | Staff attempts to approve the order | Approval is rejected |
| AC-29 | An order is not PENDING | Staff attempts to approve it | Approval is rejected |

#### US-15 - Cancel Order

| ID | Given | When | Then |
| --- | --- | --- | --- |
| AC-30 | An order is PENDING | Staff cancels the order | The order becomes CANCELLED |
| AC-31 | An order is not PENDING | Staff attempts to cancel it | Cancellation is rejected |

### Epic 05 - Product and Inventory Management

#### US-16 - Manage Products

| ID | Given | When | Then |
| --- | --- | --- | --- |
| AC-32 | An authorized staff member provides valid product information | Staff creates a product | The product is saved |
| AC-33 | An existing product is selected | Staff submits valid updated information | The product information is updated |

#### US-17 - Manage Categories

| ID | Given | When | Then |
| --- | --- | --- | --- |
| AC-34 | An authorized staff member provides valid category information | Staff creates a category | The category is saved |
| AC-35 | An existing category is selected | Staff updates its information | The category information is updated |

#### US-18 - Update Inventory

| ID | Given | When | Then |
| --- | --- | --- | --- |
| AC-36 | A product has 10 units in stock and a pending order contains 3 units | Staff successfully approves the order | The remaining stock becomes 7 units |
| AC-37 | A pending order is cancelled | Staff completes the cancellation | Stock is not reduced by that cancellation |

### Epic 06 - Wishlist and Reviews

#### US-19 - Manage Wishlist

| ID | Given | When | Then |
| --- | --- | --- | --- |
| AC-38 | An authenticated customer selects an existing product | The customer adds it to the wishlist | The product appears in the wishlist |
| AC-39 | The product is already in the active wishlist | The customer adds it again | No duplicate active wishlist entry is created |
| AC-40 | A product exists in the customer's wishlist | The customer removes it | The product is removed from the active wishlist |

#### US-20 - Submit Product Review

| ID | Given | When | Then |
| --- | --- | --- | --- |
| AC-41 | A customer has purchased a product in an approved order and has not actively reviewed it | The customer submits a rating from 1 to 5 | The review is saved |
| AC-42 | The customer has no approved order containing the product | The customer submits a review | The review is rejected |
| AC-43 | The rating is outside the range of 1 to 5 | The customer submits the review | The system rejects the rating |
| AC-44 | The customer has already actively reviewed the product | The customer submits another review | The duplicate review is rejected |

#### US-21 - Manage Reviews

| ID | Given | When | Then |
| --- | --- | --- | --- |
| AC-45 | An authorized staff member is authenticated | Staff opens review management | The system displays product reviews |

### Epic 07 - User Administration

#### US-22 - Manage User Accounts

| ID | Given | When | Then |
| --- | --- | --- | --- |
| AC-46 | An administrator is authenticated | The administrator opens account management | The system displays user accounts |
| AC-47 | An administrator provides valid account information | The administrator creates an account | The account is saved |

#### US-23 - Role-Based Authorization

| ID | Given | When | Then |
| --- | --- | --- | --- |
| AC-48 | A customer attempts to access a protected staff function | The request is submitted | Unauthorized access is prevented |
| AC-49 | A staff member attempts to access administrator-only account management | The request is submitted | Unauthorized access is prevented |
| AC-50 | A guest attempts to access a protected customer function | The request is submitted | Authentication is required or access is denied |

## 5. Acceptance Criteria Summary

| Epic | User Stories | Acceptance Criteria |
| --- | ---: | ---: |
| Account Management | 4 | 8 |
| Product Browsing | 2 | 3 |
| Shopping Cart | 3 | 6 |
| Order Management | 6 | 14 |
| Product and Inventory Management | 3 | 6 |
| Wishlist and Reviews | 3 | 8 |
| User Administration | 2 | 5 |
| Total | 23 | 50 |

## 6. Requirements Traceability

| User Story | Acceptance Criteria | Related Business Rules |
| --- | --- | --- |
| US-01 | AC-01 to AC-04 | RULE-01 to RULE-05 |
| US-02 | AC-05 to AC-06 | - |
| US-03 | AC-07 | - |
| US-04 | AC-08 | - |
| US-05 | AC-09 | RULE-06 |
| US-06 | AC-10 to AC-11 | RULE-06 |
| US-07 | AC-12 to AC-13 | RULE-10, RULE-11 |
| US-08 | AC-14 to AC-16 | RULE-12 |
| US-09 | AC-17 | - |
| US-10 | AC-18 to AC-22 | RULE-13 to RULE-19 |
| US-11 | AC-23 | - |
| US-12 | AC-24 to AC-25 | RULE-09, RULE-20 |
| US-13 | AC-26 | RULE-08 |
| US-14 | AC-27 to AC-29 | RULE-21 to RULE-23 |
| US-15 | AC-30 to AC-31 | RULE-24 |
| US-16 | AC-32 to AC-33 | RULE-08 |
| US-17 | AC-34 to AC-35 | RULE-08 |
| US-18 | AC-36 to AC-37 | RULE-23, RULE-24 |
| US-19 | AC-38 to AC-40 | RULE-09, RULE-25 |
| US-20 | AC-41 to AC-44 | RULE-26 to RULE-28 |
| US-21 | AC-45 | - |
| US-22 | AC-46 to AC-47 | RULE-07 |
| US-23 | AC-48 to AC-50 | RULE-07 to RULE-09 |

## 7. Related Documents

- [Business Requirements](Business-Requirements.md)
- [Business Rules](Business-Rules.md)
- [User Stories](User-Stories.md)

## 8. Analysis Limitations

- This document was prepared retrospectively.
- Acceptance criteria describe expected behavior.
- The application has not been independently executed
  or tested during this analysis.
- Authorization and data integrity criteria require
  further functional and security testing.
- Example quantities are illustrative test data.
- No acceptance criterion is marked as passed.
- The criteria are not formally approved by stakeholders.

## 9. Conclusion

Acceptance criteria provide a clear connection between
user stories, business rules, and functional testing.

The criteria in this document will be used as a
foundation for preparing functional test cases.
