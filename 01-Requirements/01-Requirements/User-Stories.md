
# User Stories Document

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

This document describes system requirements from
the perspective of different users.

Each user story identifies a user role, a desired
function, and the expected business value.

## 3. User Story Format

As a [user role],
I want to [perform an action],
so that [achieve a business value].

## 4. User Roles

| Role | Description |
| --- | --- |
| Guest | An unauthenticated visitor |
| Customer | A registered customer |
| Staff | A store employee |
| Administrator | A system administrator |

## 5. User Stories

### Epic 01 - Account Management

| ID | User Story | Priority |
| --- | --- | --- |
| US-01 | As a guest, I want to register an account so that I can access customer services. | High |
| US-02 | As a registered user, I want to log in so that I can access functions available to my role. | High |
| US-03 | As a registered user, I want to log out so that I can protect my account. | High |
| US-04 | As a customer, I want to update my personal information so that my account details remain accurate. | Medium |

### Epic 02 - Product Browsing

| ID | User Story | Priority |
| --- | --- | --- |
| US-05 | As a guest, I want to browse products so that I can explore available computers and accessories. | High |
| US-06 | As a visitor, I want to view product details so that I can make informed purchasing decisions. | High |

### Epic 03 - Shopping Cart

| ID | User Story | Priority |
| --- | --- | --- |
| US-07 | As a visitor, I want to add products to my shopping cart so that I can prepare for checkout. | High |
| US-08 | As a visitor, I want to update product quantities so that I can purchase the required number of items. | High |
| US-09 | As a visitor, I want to remove products from my cart so that I can change my purchase selection. | High |

### Epic 04 - Order Management

| ID | User Story | Priority |
| --- | --- | --- |
| US-10 | As a customer, I want to enter my delivery information and place an order so that I can purchase selected products. | High |
| US-11 | As a customer, I want to view payment QR information so that I can make a payment. | High |
| US-12 | As a customer, I want to view my order history and details so that I can track my purchases. | High |
| US-13 | As a staff member, I want to view customer orders so that I can manage store operations. | High |
| US-14 | As a staff member, I want to approve valid pending orders so that customer purchases can be processed. | High |
| US-15 | As a staff member, I want to cancel pending orders so that invalid orders can be rejected. | High |

### Epic 05 - Product and Inventory Management

| ID | User Story | Priority |
| --- | --- | --- |
| US-16 | As a staff member, I want to manage product information so that customers can access accurate product details. | High |
| US-17 | As a staff member, I want to manage product categories so that products can be organized effectively. | Medium |
| US-18 | As a staff member, I want inventory quantities to be updated after order approval so that stock information remains accurate. | High |

### Epic 06 - Wishlist and Reviews

| ID | User Story | Priority |
| --- | --- | --- |
| US-19 | As a customer, I want to manage my wishlist so that I can save products for future purchases. | Medium |
| US-20 | As a customer, I want to review eligible purchased products so that I can share my feedback. | Medium |
| US-21 | As a staff member, I want to manage product reviews so that customer feedback can be maintained. | Medium |

### Epic 07 - User Administration

| ID | User Story | Priority |
| --- | --- | --- |
| US-22 | As an administrator, I want to manage user accounts so that system users can be maintained. | High |
| US-23 | As an administrator, I want access to be restricted by user role so that protected functions are available only to authorized users. | High |

## 6. Product Backlog Summary

| Epic | User Stories | Number of Stories |
| --- | --- | ---: |
| Account Management | US-01 to US-04 | 4 |
| Product Browsing | US-05 to US-06 | 2 |
| Shopping Cart | US-07 to US-09 | 3 |
| Order Management | US-10 to US-15 | 6 |
| Product and Inventory Management | US-16 to US-18 | 3 |
| Wishlist and Reviews | US-19 to US-21 | 3 |
| User Administration | US-22 to US-23 | 2 |
| Total | | 23 |

## 7. Requirements Traceability

| User Story | Business Requirement | Business Rules |
| --- | --- | --- |
| US-01 | BR-01 | RULE-01 to RULE-05 |
| US-02, US-03 | BR-01 | - |
| US-04 | BR-15 | - |
| US-05, US-06 | BR-02 | RULE-06 |
| US-07 | BR-03 | RULE-10, RULE-11 |
| US-08 | BR-03 | RULE-12 |
| US-09 | BR-03 | - |
| US-10 | BR-04 | RULE-13 to RULE-19 |
| US-11 | BR-05 | - |
| US-12 | BR-06 | RULE-09, RULE-20 |
| US-13 | BR-08 | RULE-08 |
| US-14 | BR-08, BR-09 | RULE-21 to RULE-23 |
| US-15 | BR-08 | RULE-24 |
| US-16, US-17 | BR-07 | RULE-08 |
| US-18 | BR-09 | RULE-22, RULE-23 |
| US-19 | BR-12 | RULE-09, RULE-25 |
| US-20 | BR-13 | RULE-26 to RULE-28 |
| US-21 | BR-14 | - |
| US-22 | BR-10 | RULE-07 |
| US-23 | BR-11 | RULE-06 to RULE-09 |

A dash indicates that no specific rule from
the current Business Rules Document is mapped.

## 8. Priority Definition

| Priority | Description |
| --- | --- |
| High | Essential to core business operations |
| Medium | Supports business operations and user experience |
| Low | Optional improvement or future enhancement |

Priorities are proposed for this retrospective
portfolio and do not represent an approved
stakeholder backlog.

## 9. Related Documents

- [Business Requirements](Business-Requirements.md)
- [Business Rules](Business-Rules.md)

## 10. Analysis Notes

- User stories were prepared retrospectively based
  on the existing academic team project.
- User roles and functions were identified from
  the application controllers and authorization filter.
- Business values and priorities are proposed
  from a Business Analysis perspective.
- Payment QR display does not confirm payment success.
- User stories do not represent verified test results.
- Acceptance criteria will be documented separately.
