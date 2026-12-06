
# System Diagrams

This folder contains system modeling diagrams
for the Computer Shop Management System.

## 1. Use Case Diagram

The Use Case Diagram illustrates the interactions
between users and the main system functions.

### Actors

- Guest
- Customer
- Staff
- Administrator

### Diagram

![Use Case Diagram](Use-Case-Diagram.png)

### Business Analysis Notes

- Guests can browse products and manage shopping carts.
- Customers must log in before placing orders.
- Staff manage products, categories, orders and reviews.
- Administrators can access staff management functions
  and manage user accounts.

## 2. Activity Diagram

The Activity Diagram describes the order placement
and order processing workflows.

### Diagram

![Activity Diagram](Activity-Diagram.png)

### Customer Checkout

1. Browse products and manage the shopping cart.
2. Request checkout.
3. Verify customer authentication and cart availability.
4. Enter delivery information.
5. Validate customer information and product quantities.
6. Calculate the total order amount.
7. Create an order with PENDING status.
8. Clear the shopping cart and display payment QR information.

### Staff Order Processing

1. Open the order management page.
2. Select an order and request approval or cancellation.
3. Validate the order status.
4. Check product availability before approval.
5. Approve or cancel the pending order.
6. Update inventory after successful approval.

### Alternative Flows

- Customer is not authenticated.
- Shopping cart is empty.
- Required delivery information is missing.
- Product quantity exceeds available stock.
- Order creation fails.
- Order is not in PENDING status.
- Available stock is insufficient during approval.
- An approval or cancellation transaction fails.

### Related Requirements

- BR-04: Order Placement
- BR-05: Payment QR Display
- BR-08: Order Processing
- BR-09: Inventory Management

### Related Business Rules

- RULE-13 to RULE-19: Checkout and Order Placement
- RULE-21 to RULE-24: Order and Inventory Management

### Related User Stories

- US-10: Place Order
- US-11: View Payment QR
- US-14: Approve Order
- US-15: Cancel Order
- US-18: Update Inventory

### Related Acceptance Criteria

- AC-18 to AC-23
- AC-27 to AC-31
- AC-36 to AC-37

## 3. Related Documents

- [Business Requirements](../01-Requirements/Business-Requirements.md)
- [Business Rules](../01-Requirements/Business-Rules.md)
- [User Stories](../01-Requirements/User-Stories.md)
- [Acceptance Criteria](../01-Requirements/Acceptance-Criteria.md)

## 4. Analysis Notes

These diagrams were prepared retrospectively based
on the original PRJ301 academic team project.

The activity diagram was derived from:

- OrderController.java
- OrderDAO.java
- AuthorizationFilter.java

Displaying payment QR information does not confirm
successful payment.

Inventory is reduced when an order is successfully
approved, not when the customer places an order.

The diagrams represent selected application workflows
identified through source code analysis.

Functional behavior has not been independently
tested during this portfolio preparation.
