================================================================================

Green Connect: Farmer-to-Consumer Vegetable Marketplace

Software Requirement Specifications (SRS)

================================================================================



OVERVIEW

--------

This repository contains the Software Requirement Specifications (SRS) document 

(`Sameer_SRS.docx`) for Green Connect, a web-based marketplace that enables 

farmers to sell fresh vegetables directly to consumers. 



By removing intermediaries, Green Connect helps farmers earn a fair share and 

gives consumers transparent pricing, clear stock availability, and a simple 

cash-on-delivery (COD) ordering experience.



DOCUMENT CONTENTS

-----------------

The `Sameer_SRS.docx` document covers:

1. Introduction: Purpose, scope, product perspective, user characteristics, 

   comparative analysis of existing systems, and proposed technologies.

2. Requirements: Functional requirements (FR001–FR014) and non-functional 

   requirements (usability, performance, accuracy, security, reliability, 

   portability, maintainability, scalability).

3. Use Cases & System Models: 

   - System-Level Use Case Diagram & 7 detailed use cases (UC001–UC007)

   - Sequence Diagram (Order placement & stock locking transaction)

   - Level 0 Data Flow Diagram (DFD)

   - Entity Relationship (ER) Diagram & database schema overview

   - Assumptions and dependencies

4. References



USER ROLES

----------

- Visitor: Can browse and search vegetable listings without logging in.

- Consumer (Buyer): Registers/logs in, searches vegetables, manages basket, 

  places cash-on-delivery orders, and tracks order history.

- Farmer (Seller): Registers/logs in, adds/updates/deletes vegetable listings 

  (price, quantity, unit), and updates the status of incoming orders.

- Administrator: Oversees the marketplace, views records, blocks/unblocks user 

  accounts, hides/shows listings, and manages orders.



CORE FEATURES (IN SCOPE)

------------------------

- Role-based authentication and access control

- Product listing, editing, searching, and category filtering

- Shopping basket with stock validation

- Atomic order placement using database transactions (COD only)

- Order status tracking (Pending -> Delivered / Cancelled)

- Administrative moderation controls



Out of Scope: Online payments (cards/wallets), third-party courier/live 

tracking, in-app chat/ratings, and native mobile apps (English web only).



PROPOSED TECHNOLOGY STACK

-------------------------

- Frontend: HTML5, CSS3, JavaScript

- Backend: Node.js, Express.js

- Database: MySQL (tables: users, products, orders, order_items, sessions)

- Security: bcryptjs (password hashing), express-session, helmet

- Tools: Visual Studio Code, Git, GitHub



PROJECT DETAILS

---------------

- Document File: Sameer_SRS.docx

- Submitted by: Muhammad Sameer (S23BINFT1M01190)

- Submitted to: Dr. Sulaman Javed

- Department: Department of Information Technology, Faculty of Computing

- Institution: The Islamia University of Bahawalpur



HOW TO USE

----------

Download or open `Sameer_SRS.docx` using Microsoft Word, Google Docs, or 

LibreOffice Writer to view the full specification and diagrams.
