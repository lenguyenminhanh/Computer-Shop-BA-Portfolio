
# System Diagrams

This folder contains system modeling diagrams
for the Computer Shop Management System.

## 1. Use Case Diagram

The Use Case Diagram illustrates interactions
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
3. Verify authentication and cart availability.
4. Enter delivery information.
5. Validate customer information and product quantities.
6. Calculate the total order amount.
7. Create an order with PENDING status.
8. Clear the cart and display payment QR information.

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

### Customer Shopping

- Browse products and view product details.
- Manage shopping cart items.
- Log in as a customer before checkout.
- Submit delivery information.
- Create a pending order.
- View payment QR information.

### Order Processing

| Action | Result | Inventory Impact |
| --- | --- | --- |
| Approve a valid order | APPROVED | Stock is reduced |
| Cancel a pending order | CANCELLED | No stock reduction |
| Reject approval due to insufficient stock | Remains PENDING | No committed stock change |

### Supporting Business Operations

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

## 4. Entity Relationship Diagram (ERD)

The ERD illustrates the logical data structure
of the Computer Shop Management System.

### Diagram

![Entity Relationship Diagram](ERD.png)

### 4.1 Database Entities

| Entity | Description |
| --- | --- |
| account | Stores user account and profile information |
| category | Organizes products into categories |
| product | Stores product information, prices and stock quantities |
| orders | Stores customer orders and delivery information |
| order_items | Stores products, quantities and prices within orders |
| wishlist | Associates customers with their favorite products |
| review | Stores customer ratings and product reviews |

### 4.2 Entity Relationships

| Parent Entity | Child Entity | Relationship | Logical Reference |
| --- | --- | --- | --- |
| account | orders | One-to-Many | account_id |
| account | wishlist | One-to-Many | account_id |
| account | review | One-to-Many | account_id |
| category | product | One-to-Many | category_id |
| orders | order_items | One-to-Many | order_id |
| product | order_items | One-to-Many | product_id |
| product | wishlist | One-to-Many | product_id |
| product | review | One-to-Many | product_id |

### 4.3 Data Model Notes

- Each entity has an ID mapped as a primary key.
- Username is mapped as a unique account attribute.
- An account can be associated with multiple orders.
- An order contains product information through order_items.
- The order_items entity connects orders and products.
- The wishlist entity connects accounts and products.
- The review entity connects accounts and products.
- Product inventory is represented by stock_quantity.
- User permissions are associated with the account role.
- The is_deleted attribute supports soft deletion.
- The shopping cart has no separate persistent entity
  in the reviewed source code.

### 4.4 Diagram Legend

| Symbol | Meaning |
| --- | --- |
| PK | Primary Key |
| UQ | Unique attribute mapping |
| REF | Logical reference to another entity |
| 1 | One |
| 0..* | Zero or many |

### 4.5 Data Model Limitations

The ERD was reconstructed from the Java Persistence API
(JPA) entity classes and application logic.

The available SQL script contains INSERT statements
but does not provide complete table creation statements.

Therefore, the relationships represent logical data
associations rather than independently verified
database-level foreign key constraints.

The checkout workflow requires at least one order item,
but this is not presented as a database-level constraint.

## 5. Requirements Traceability

| Diagram | Related Requirements |
| --- | --- |
| Use Case Diagram | BR-01 to BR-15 |
| Activity Diagram | BR-04, BR-05, BR-08, BR-09 |
| Business Flow | BR-02 to BR-15 |
| ERD | Account, product, order, inventory, wishlist and review requirements |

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

## 6. Related Documents

- [Business Requirements](../01-Requirements/Business-Requirements.md)
- [Business Rules](../01-Requirements/Business-Rules.md)
- [User Stories](../01-Requirements/User-Stories.md)
- [Acceptance Criteria](../01-Requirements/Acceptance-Criteria.md)

## 7. Source References

### Application Controllers

- AccountController.java
- ProductController.java
- CategoryController.java
- OrderController.java
- WishlistController.java
- ReviewController.java
- AuthorizationFilter.java
- OrderDAO.java

### Database Entity Classes

- AccountDTO.java
- CategoryDTO.java
- ProductDTO.java
- OrderDTO.java
- OrderItemDTO.java
- WishlistDTO.java
- ReviewDTO.java

### Database Script

- COMPUTER_SHOP_DB_Script.sql

## 8. Analysis Notes

These diagrams were prepared retrospectively based
on the original PRJ301 academic team project.

The diagrams describe selected application functions,
business processes and logical data relationships.

Displaying payment QR information does not confirm
successful payment.

Inventory is reduced after successful order approval,
not when the customer places an order.

Supporting operations are not mandatory steps in
every customer order.

The ERD represents a reconstructed logical data model.

No actual customer records, account credentials,
or payment account details are included.

Functional behavior and database constraints have not
been independently tested during this analysis.
