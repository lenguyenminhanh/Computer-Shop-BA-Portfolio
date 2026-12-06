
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
2. Select an order.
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

## 3. Business Process Flow

The Business Flow Diagram provides a high-level
overview of online shopping, order processing,
and supporting business operations.

### Diagram

![Business Flow](Business-Flow.png)

### 3.1 Customer Shopping

- Browse products and view product details.
- Add, update or remove shopping cart items.
- Log in as a customer before checkout.
- Submit delivery information.
- Create a pending order.
- View payment QR information.

### 3.2 Order Processing

Staff and administrators manage pending orders.

| Action | Result | Inventory Impact |
| --- | --- | --- |
| Approve a valid order | APPROVED | Stock is reduced |
| Cancel a pending order | CANCELLED | No stock reduction |
| Reject approval due to insufficient stock | Remains PENDING | No committed stock change |

### 3.3 Supporting Business Operations

| Process | Responsible Role |
| --- | --- |
| Product Management | Staff, Administrator |
| Category Management | Staff, Administrator |
| Inventory Management | Staff, Administrator |
| Order History | Customer |
| Wishlist Management | Customer |
| Profile Management | Customer |
| Product Review Submission | Eligible Customer |
| Review Management | Staff, Administrator |
| Account Administration | Administrator |

### 3.4 Business Rules

- Customers must log in before placing orders.
- Orders must contain valid products and quantities.
- New customer orders have a PENDING status.
- Only pending orders can be approved or cancelled.
- Inventory must be checked again before approval.
- Inventory is reduced after successful approval.
- Customers can review products from approved orders.
- Product ratings must be between 1 and 5.
- Duplicate active product reviews are not allowed.

## 4. Requirements Traceability

| Diagram | Related Requirements |
| --- | --- |
| Use Case Diagram | BR-01 to BR-15 |
| Activity Diagram | BR-04, BR-05, BR-08, BR-09 |
| Business Flow | BR-02 to BR-15 |

### Related Business Rules

- RULE-06 to RULE-09: Authorization
- RULE-10 to RULE-12: Shopping Cart
- RULE-13 to RULE-20: Checkout and Order Placement
- RULE-21 to RULE-24: Order and Inventory Management
- RULE-25: Wishlist Management
- RULE-26 to RULE-28: Product Ratings and Reviews

### Related User Stories

- US-05 to US-12: Customer Shopping
- US-13 to US-18: Order and Inventory Management
- US-19 to US-21: Wishlist and Reviews
- US-22 to US-23: User Administration

## 5. Related Documents

- [Business Requirements](../01-Requirements/Business-Requirements.md)
- [Business Rules](../01-Requirements/Business-Rules.md)
- [User Stories](../01-Requirements/User-Stories.md)
- [Acceptance Criteria](../01-Requirements/Acceptance-Criteria.md)

## 6. Source References

The diagrams were prepared by reviewing the original
application components:

- AccountController.java
- ProductController.java
- CategoryController.java
- OrderController.java
- OrderDAO.java
- WishlistController.java
- ReviewController.java
- AuthorizationFilter.java

## 7. Analysis Notes

These diagrams were prepared retrospectively based
on the original PRJ301 academic team project.

The Business Flow represents selected business
operations rather than every administrative function.

Displaying payment QR information does not confirm
successful payment.

Inventory is reduced when an order is successfully
approved, not when the customer places an order.

Supporting operations are related business functions
and are not mandatory steps in every customer order.

Functional behavior has not been independently tested
during this portfolio preparation.
