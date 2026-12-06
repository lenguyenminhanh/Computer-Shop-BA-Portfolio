
# Business Requirements Document (BRD)

## 1. Document Information

| Information | Details |
| --- | --- |
| Project | Computer Shop Management System |
| Prepared by | Le Nguyen Minh Anh |
| University | FPT University |
| Course | PRJ301 |
| Document Version | 1.0 |
| Document Type | Retrospective Business Analysis |

## 2. Executive Summary

The Computer Shop Management System is a web-based
application that supports online computer shopping
and store management.

The system connects customers, staff, and administrators
through a centralized platform for product browsing,
order processing, inventory management, and account
management.

## 3. Business Problem

Managing products, customer orders, and inventory
manually may result in:

- Incorrect inventory information.
- Inefficient order processing.
- Difficulty tracking customer orders.
- Inconsistent management of product information.
- Limited access to shopping services.

These problems represent the business needs addressed
by the system rather than measured findings from
an actual business organization.

## 4. Business Objectives

| ID | Business Objective |
| --- | --- |
| BO-01 | Provide an online shopping platform for customers. |
| BO-02 | Simplify product and category management. |
| BO-03 | Support efficient order processing. |
| BO-04 | Maintain accurate inventory information. |
| BO-05 | Provide appropriate access based on user roles. |
| BO-06 | Support customer feedback and product reviews. |

## 5. Stakeholders

| Stakeholder | Description |
| --- | --- |
| Guest | Browses products before registering or logging in. |
| Customer | Purchases products and manages personal orders. |
| Staff | Manages products, inventory, orders, and reviews. |
| Administrator | Manages user accounts and store operations. |

## 6. Project Scope

### 6.1 In Scope

- Account registration and authentication
- Customer profile management
- Product browsing and product details
- Product and category management
- Shopping cart management
- Checkout and order placement
- QR payment information display
- Order approval and cancellation
- Inventory management
- Order history
- Wishlist management
- Product ratings and reviews
- Role-based access control

### 6.2 Outside the Scope of This Analysis

- Automated bank payment verification
- Third-party delivery tracking
- Supplier management
- Multi-store inventory management
- Mobile application
- Advanced financial reporting

## 7. Business Requirements

| ID | Requirement | Priority |
| --- | --- | --- |
| BR-01 | The business shall provide account registration and authentication. | High |
| BR-02 | Customers shall be able to browse products and view product details. | High |
| BR-03 | Customers shall be able to manage products in their shopping carts. | High |
| BR-04 | Customers shall be able to place orders online. | High |
| BR-05 | The system shall display payment QR information for customer orders. | High |
| BR-06 | Customers shall be able to view their order history and details. | High |
| BR-07 | Authorized staff shall be able to manage products and categories. | High |
| BR-08 | Authorized staff shall be able to approve or cancel pending orders. | High |
| BR-09 | The system shall update inventory when an order is approved. | High |
| BR-10 | Administrators shall be able to manage user accounts and roles. | High |
| BR-11 | The system shall restrict functions according to user roles. | High |
| BR-12 | Customers shall be able to manage their wishlist. | Medium |
| BR-13 | Eligible customers shall be able to submit product ratings and reviews. | Medium |
| BR-14 | Authorized staff shall be able to manage product reviews. | Medium |
| BR-15 | Customers shall be able to update their personal information. | Medium |

## 8. Non-Functional Requirements

The following are proposed quality requirements.
They have not been formally measured or validated.

| ID | Category | Requirement |
| --- | --- | --- |
| NFR-01 | Usability | The interface should be easy to understand and navigate. |
| NFR-02 | Security | Protected functions should require appropriate authorization. |
| NFR-03 | Data Integrity | Order and inventory data should remain consistent. |
| NFR-04 | Reliability | Invalid operations should display meaningful error messages. |
| NFR-05 | Maintainability | The application should follow an organized code structure. |

## 9. Business Constraints

- The project was developed in an academic environment.
- The application uses Java web technologies.
- Microsoft SQL Server is used for database management.
- QR payment display does not confirm successful payment.
- Available project resources and development time are limited.

## 10. Business Success Criteria

The proposed success criteria are:

- Customers can browse products and place valid orders.
- Invalid order quantities are rejected.
- Staff can approve or cancel pending orders.
- Inventory is updated after successful order approval.
- Customers can access their own order history.
- Protected functions are restricted by user roles.
- Eligible customers can submit valid product reviews.

These criteria require functional testing before
they can be considered achieved.

## 11. Requirements Traceability

The requirement IDs in this document will be used
to connect business requirements with:

- Business Rules
- User Stories
- Acceptance Criteria
- Use Case Diagrams
- Functional Test Cases

## 12. Document Notes

This document was prepared retrospectively based on
the existing PRJ301 academic team project.

Business requirements were derived from the available
application source code.

Requirement priorities, quality requirements, business
problem statements, and success criteria represent
proposed analysis rather than formally approved
stakeholder requirements.

The application has not been independently tested
as part of this document preparation.
