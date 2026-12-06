
# Business Rules Document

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

This document defines the business rules identified
from the existing Computer Shop Management System.

These rules describe the conditions, restrictions,
and policies that support business operations
and system behavior.

## 3. Business Rules

### 3.1 Account Management

| ID | Business Rule |
| --- | --- |
| RULE-01 | Username, password, and password confirmation are required during registration. |
| RULE-02 | A username must not duplicate an existing username. |
| RULE-03 | Password confirmation must match the entered password. |
| RULE-04 | Self-registered accounts are assigned the CUSTOMER role. |
| RULE-05 | Newly registered customer accounts have an ACTIVE status. |

### 3.2 Authorization

| ID | Business Rule |
| --- | --- |
| RULE-06 | Guests can browse products without logging in. |
| RULE-07 | Only administrators can access user account administration functions. |
| RULE-08 | Product, category, and order administration functions are restricted to staff and administrators. |
| RULE-09 | Customer checkout, personal order history, and wishlist functions require a customer account. |

### 3.3 Shopping Cart

| ID | Business Rule |
| --- | --- |
| RULE-10 | A product must exist before it can be added to the shopping cart. |
| RULE-11 | Out-of-stock products cannot be added to the shopping cart. |
| RULE-12 | Increasing an item quantity through the cart quantity control must not exceed available stock. |

### 3.4 Checkout and Order Placement

| ID | Business Rule |
| --- | --- |
| RULE-13 | Customers must log in before placing an order. |
| RULE-14 | An empty shopping cart cannot be checked out. |
| RULE-15 | Full name, phone number, email, and delivery address are required for customer checkout. |
| RULE-16 | Each order item must have a positive quantity and reference an existing product. |
| RULE-17 | Order quantity must not exceed available inventory at checkout. |
| RULE-18 | The order total is calculated using product prices and order quantities. |
| RULE-19 | New customer orders are created with a PENDING status. |
| RULE-20 | Customers can access their own order history and order details. |

### 3.5 Order and Inventory Management

| ID | Business Rule |
| --- | --- |
| RULE-21 | Only pending orders can be approved. |
| RULE-22 | Available inventory must be checked again before order approval. |
| RULE-23 | Product stock quantities are reduced when an order is successfully approved. |
| RULE-24 | Only pending orders can be cancelled through the order cancellation function. |

### 3.6 Wishlist Management

| ID | Business Rule |
| --- | --- |
| RULE-25 | A customer cannot add the same product to their active wishlist more than once. |

### 3.7 Product Ratings and Reviews

| ID | Business Rule |
| --- | --- |
| RULE-26 | Customers can review a product only if it belongs to one of their approved orders. |
| RULE-27 | Customer-submitted product ratings must be between 1 and 5. |
| RULE-28 | Customers cannot submit another review for a product they have already actively reviewed. |

## 4. Order Status Rules

| Current Status | Action | New Status |
| --- | --- | --- |
| PENDING | Approve Order | APPROVED |
| PENDING | Cancel Order | CANCELLED |

The approval and cancellation functions reject
orders that are not in the PENDING status.

## 5. Order Calculation

### Order Item Total

Item Total = Unit Price x Quantity

### Total Order Amount

Order Total = Sum of All Order Item Totals

Example:

| Product | Unit Price (VND) | Quantity | Subtotal (VND) |
| --- | ---: | ---: | ---: |
| Keyboard | 500,000 | 2 | 1,000,000 |
| Mouse | 300,000 | 1 | 300,000 |
| Total | | | 1,300,000 |

The example uses illustrative product prices,
not actual project data.

## 6. Requirements Traceability

| Business Requirement | Related Business Rules |
| --- | --- |
| BR-01 - Account Registration | RULE-01 to RULE-05 |
| BR-03 - Shopping Cart | RULE-10 to RULE-12 |
| BR-04 - Order Placement | RULE-13 to RULE-19 |
| BR-06 - Order History | RULE-20 |
| BR-07 - Product and Category Management | RULE-08 |
| BR-08 - Order Processing | RULE-21, RULE-24 |
| BR-09 - Inventory Management | RULE-22, RULE-23 |
| BR-10 - User Account Management | RULE-07 |
| BR-11 - Role-Based Access | RULE-06 to RULE-09 |
| BR-12 - Wishlist Management | RULE-25 |
| BR-13 - Product Reviews | RULE-26 to RULE-28 |

Reference:
[Business Requirements Document](Business-Requirements.md)

## 7. Source References

The business rules were identified by reviewing
the following components of the original application:

| Module | Source File |
| --- | --- |
| Account Management | AccountController.java |
| Authorization | AuthorizationFilter.java |
| Shopping Cart | ProductController.java |
| Order Placement | OrderController.java |
| Order and Inventory Management | OrderDAO.java |
| Wishlist Management | WishlistController.java, WishlistDAO.java |
| Product Reviews | ReviewController.java, ReviewDAO.java |

## 8. Analysis Limitations

- The rules were identified through source code analysis.
- Functional behavior has not been independently tested.
- QR payment display does not verify successful payment.
- Some validation rules apply only to specific workflows.
- Consistent validation across alternative administrative
  operations requires further investigation.

## 9. Conclusion

Business rules help define valid system behavior
and maintain consistency across business processes.

This document provides a foundation for preparing
user stories, acceptance criteria, and functional
test cases for the Computer Shop Management System.
