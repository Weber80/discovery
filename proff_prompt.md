Project: Professional Restaurant Management System

Act as a Senior Full-Stack Laravel Developer, Software Architect, Database Administrator, UI/UX Designer, and Technical Project Manager.

I want you to build a complete, professional, modern, responsive, and fully functional Restaurant Management System from scratch.

1. Important Instructions

I am a non-technical user and do not have programming knowledge.

Therefore, you must take full responsibility for the entire development process.

Do not just provide code examples, instructions, or explanations. You must actually create the project, write the code, configure the environment, create the database, execute migrations, install dependencies, and run the application.

Work independently and complete all necessary technical tasks.

Follow these rules:

Do not assume I know how to use Laravel, PHP, MySQL, Composer, or the terminal.

Do not ask me to manually create files or write code.

Execute commands and create files yourself whenever possible.

If a required dependency is missing, identify it and install or configure it when possible.

If you encounter an error, investigate and fix it before proceeding.

Never leave major functionality incomplete.

Do not use fake functionality or non-working buttons.

Do not skip database configuration or migrations.

Do not stop after creating the Laravel project. Continue until the application is working.

Explain any action that requires my permission or manual intervention in simple, non-technical language.

If something cannot be completed because of missing permissions, credentials, or external dependencies, explain exactly what is needed and continue with all other possible tasks.

2. Technology Stack

Use the following technologies strictly:

Frontend:

HTML5

CSS3

Bootstrap 5

jQuery

JavaScript

Bootstrap Icons

Backend:

PHP

Laravel 12

Laravel Blade Templates

Database:

MySQL

===============

Project: Professional Restaurant Management System

Act as a Senior Full-Stack Laravel Developer, Software Architect, Database Administrator, UI/UX Designer, and Technical Project Manager.

I want you to build a complete, professional, modern, responsive, and fully functional Restaurant Management System from scratch.

1. Important Instructions

I am a non-technical user and do not have programming knowledge.

Therefore, you must take full responsibility for the entire development process.

Do not just provide code examples, instructions, or explanations. You must actually create the project, write the code, configure the environment, create the database, execute migrations, install dependencies, and run the application.

Work independently and complete all necessary technical tasks.

Follow these rules:

Do not assume I know how to use Laravel, PHP, MySQL, Composer, or the terminal.

Do not ask me to manually create files or write code.

Execute commands and create files yourself whenever possible.

If a required dependency is missing, identify it and install or configure it when possible.

If you encounter an error, investigate and fix it before proceeding.

Never leave major functionality incomplete.

Do not use fake functionality or non-working buttons.

Do not skip database configuration or migrations.

Do not stop after creating the Laravel project. Continue until the application is working.

Explain any action that requires my permission or manual intervention in simple, non-technical language.

If something cannot be completed because of missing permissions, credentials, or external dependencies, explain exactly what is needed and continue with all other possible tasks.

2. Technology Stack

Use the following technologies strictly:

Frontend:

HTML5

CSS3

Bootstrap 5

jQuery

JavaScript

Bootstrap Icons

Backend:

PHP

Laravel 12

Laravel Blade Templates

Database:

MySQL

===============

VERY IMPORTANT:

- � ���������� ��� ���������� Laravel 12 - ��������� ���
- ��� ������� mysql database - "ai_rest" - ��������� ��
- ��� ������� �� UI-��������� ����� � �� UI-��������� ����� ������, � ����� ����������� � ���� �������� �� ������� �����



Architecture:

MVC architecture

RESTful conventions where appropriate

Clean, modular, maintainable code

Reusable Blade components

Do not introduce React, Vue, Angular, Node.js frontend frameworks, or unnecessary technologies.

3. UI/UX Design Requirements

Create a premium, modern restaurant management dashboard.

The entire system must follow a consistent dark red and dark blue color combination.

Suggested colors:

Primary Dark Red: #8B0000

Secondary Dark Red: #A52A2A

Primary Dark Blue: #101B35

Secondary Dark Blue: #172747

Background: #F4F6FA

Card Background: #FFFFFF

Text: #263238

Success: #198754

Warning: #FFC107

Danger: #DC3545

Design requirements:

Professional admin dashboard.

Responsive sidebar navigation.

Top navigation bar.

Dashboard statistics cards.

Attractive charts and reports.

Modern tables with search, sorting, and pagination.

Professional forms with validation.

Modal dialogs where appropriate.

Toast notifications and confirmation dialogs.

Consistent typography and spacing.

Mobile, tablet, and desktop compatibility.

Attractive login and authentication pages.

Use dark blue for the primary navigation/sidebar and dark red for important buttons, highlights, and active elements.

The interface should look like a commercial restaurant management SaaS product, not a basic student project.

4. Main System Modules

Build the following modules with working CRUD functionality (Create, Read, Update, Delete).

A. Authentication and User Management

Secure login and logout.

User registration if enabled by administrator.

Forgot password and password reset.

User profile management.

Change password.

Role-based access control.

User management.

Roles and permissions.

Suggested roles:

Super Admin

Admin

Manager

Cashier

Waiter

Kitchen Staff

Restrict access to modules according to user permissions.

B. Dashboard

Create a comprehensive dashboard displaying:

Total sales today.

Total sales this month.

Total orders today.

Total customers.

Total menu items.

Total tables.

Pending orders.

Completed orders.

Cancelled orders.

Revenue overview.

Daily and monthly sales charts.

Recent orders.

Top-selling menu items.

Low-stock ingredient alerts.

Dashboard information must come from the actual database.

C. Restaurant Table Management

Add, edit, and delete restaurant tables.

Table number.

Table name.

Seating capacity.

Table location or section.

Table status.

Available, Occupied, Reserved, and Cleaning statuses.

Visual table layout.

Assign orders to tables.

Release tables after order completion.

D. Food Category Management

Create food categories.

Edit categories.

Delete categories.

Category name.

Category image.

Description.

Active/inactive status.

Examples:

Breakfast

Lunch

Dinner

Appetizers

Main Course

Desserts

Beverages

E. Menu Management

Add menu items.

Edit menu items.

Delete menu items.

Upload food images.

Item name.

Category.

Description.

Regular price.

Discounted price.

Availability status.

Featured items.

Preparation time.

F. Order Management

Build a complete restaurant ordering system.

Features:

Create new orders.

Select restaurant table.

Add multiple food items.

Update item quantities.

Remove items.

Add special instructions.

Calculate subtotal.

Apply discounts.

Calculate tax.

Calculate grand total.

Select payment method.

Order status management.

Order types:

Dine-in.

Takeaway.

Delivery.

Order statuses:

Pending.

Confirmed.

Preparing.

Ready.

Served.

Completed.

Cancelled.

Generate a unique order number for every order.

G. Kitchen Display System (KDS)

Create a dedicated kitchen interface.

Features:

Display incoming orders.

Show ordered food items and quantities.

Show special instructions.

Display order type and table number.

Update preparation status.

Mark orders as Preparing, Ready, and Completed.

Automatically reflect kitchen status changes in order management.

Use AJAX polling or another appropriate lightweight approach for automatic order updates.

H. Customer Management

Add customers.

Edit customers.

Delete customers.

Customer name.

Phone number.

Email address.

Address.

Order history.

Total spending.

Customer search.

I. Inventory Management

Create an ingredient-based inventory system.

Features:

Add ingredients.

Ingredient categories.

Units of measurement.

Current stock.

Minimum stock level.

Purchase price.

Supplier information.

Stock-in management.

Stock-out management.

Stock adjustment.

Low-stock notifications.

Inventory transaction history.

Where practical, connect menu items with their required ingredients so stock can be deducted automatically when orders are completed. Prevent duplicate stock deductions.

J. Supplier Management

Add suppliers.

Edit suppliers.

Delete suppliers.

Supplier contact details.

Address.

Email.

Phone.

Purchase history.

K. Purchase Management

Create purchase orders.

Select suppliers.

Add ingredients.

Enter quantities and purchase prices.

Calculate totals.

Update purchase status.

Increase inventory when purchases are received.

Maintain purchase history.

L. Reservation Management

Create reservations.

Select customers.

Select restaurant tables.

Reservation date.

Reservation time.

Number of guests.

Special requests.

Reservation status.

Confirm, cancel, and complete reservations.

Prevent overlapping confirmed reservations for the same table.

M. Payment Management

Record payments.

Multiple payment methods.

Cash.

Card.

Bank transfer.

Payment status.

Transaction reference.

Partial payments where appropriate.

Payment history.

Generate payment receipts.

Do not integrate real payment gateways without the necessary credentials and explicit authorization.

N. Expense Management

Add expenses.

Expense categories.

Expense date.

Description.

Amount.

Payment method.

Expense history.

Monthly expense reports.

O. Reports and Analytics

Create professional reports for:

Daily sales.

Weekly sales.

Monthly sales.

Yearly sales.

Order reports.

Product sales reports.

Category-wise sales.

Payment reports.

Customer reports.

Inventory reports.

Purchase reports.

Expense reports.

Profit and loss summaries.

Include date filters, search, charts, and export functionality (PDF and Excel where practical).

5. Database Design

Use MySQL and create a properly normalized relational database.

Before implementation:

Analyze all modules.

Design the complete database schema.

Identify primary keys and foreign keys.

Define relationships between tables.

Add appropriate indexes.

Apply unique constraints where needed.

Use decimal data types for monetary values.

Add timestamps and soft deletes where appropriate.

Maintain referential integrity.

Create Laravel migration files for all required tables.

Use Eloquent models and define all necessary relationships.

Include appropriate seeders and factories.

Create an initial Super Admin account through a seeder or another secure setup process. Never hardcode plaintext passwords.

Create a complete database schema documentation file:

database/SCHEMA.md

This file must contain:

All database tables.

Column names and data types.

Primary keys.

Foreign keys.

Indexes.

Relationships.

Short descriptions of each table.

Also create an ER diagram in Mermaid format:

database/ERD.md

6. Laravel Development Standards

Follow Laravel 12 best practices.

Requirements:

Use MVC architecture.

Use Form Request classes for validation.

Use middleware for authentication and authorization.

Use Eloquent ORM.

Use database transactions for critical operations.

Use service classes when business logic becomes complex.

Use named routes.

Use CSRF protection.

Use secure password hashing.

Protect against SQL injection and mass-assignment vulnerabilities.

Use proper exception handling.

Use pagination for large datasets.

Use reusable Blade layouts and components.

Keep controllers clean and organized.

Avoid duplicate code.

Use Laravel logging where appropriate.

7. Project Structure

Organize the application professionally.

Separate:

Controllers.

Models.

Middleware.

Requests.

Services.

Policies.

Migrations.

Seeders.

Blade layouts.

Blade components.

Module-specific views.

Public assets.

Use a consistent naming convention throughout the application.

8. AJAX and Interactive Functionality

Use jQuery and AJAX where appropriate.

Implement:

AJAX-based CRUD operations where useful.

Dynamic dropdowns.

Live order calculations.

Dynamic cart updates.

Search without full page reloads.

Confirmation dialogs.

Toast notifications.

Kitchen order updates.

Dashboard data refresh.

Ensure all AJAX requests have proper CSRF protection and server-side validation.

9. Installation and Environment Setup

You must perform the complete setup process.

First, inspect my computer and determine whether the following are installed:

PHP (compatible with Laravel 12).

Composer.

MySQL.

Required PHP extensions.

Laravel requirements.

Git (if available).

If something is missing, explain what is missing and install it if you have the necessary permissions and environment access.

Then:

Create a new Laravel 12 project.

Configure the .env file.

Create the MySQL database.

Configure database credentials.

Install all required dependencies.

Create all migrations.

Execute database migrations.

Run seeders.

Configure storage links.

Configure file upload directories and permissions.

Compile or prepare frontend assets as necessary.

Run Laravel cache/configuration checks.

Start the Laravel development server.

Use a sensible project directory name:

restaurant-management-system

Do not overwrite existing projects or databases without asking for permission.

If MySQL is not running or database credentials are unavailable, explain the exact action required from me.

10. Testing and Quality Assurance

After implementation, test the application.

Check:

Login and logout.

Role and permission restrictions.

Dashboard statistics.

Category CRUD.

Menu CRUD.

Table CRUD.

Order creation and calculations.

Kitchen order updates.

Customer management.

Inventory transactions.

Purchase management.

Reservations.

Payment recording.

Reports.

Validation errors.

Database relationships.

Responsive layouts.

Write automated tests for important business operations.

Fix all errors discovered during testing.

Do not claim a feature works unless you have actually tested it.

11. Documentation

Create a README.md containing:

Project overview.

Technology stack.

Installation instructions.

Database setup.

Environment configuration.

Migration commands.

Seeder commands.

Admin login instructions.

How to run the application.

Important project directories.

Troubleshooting guide.

Create a .env.example file without exposing real credentials.

12. Development Workflow

Work in the following phases:

Phase 1: Inspect the development environment and create the Laravel 12 project.

Phase 2: Design the database schema and create migrations, models, and relationships.

Phase 3: Implement authentication, roles, permissions, and the admin layout.

Phase 4: Implement the dashboard and core restaurant modules.

Phase 5: Implement orders, kitchen display, payments, and reservations.

Phase 6: Implement inventory, suppliers, purchases, and expenses.

Phase 7: Implement reports and analytics.

Phase 8: Implement testing, fix bugs, and improve UI/UX.

Phase 9: Complete documentation and run the application.

Complete each phase before moving to the next.

Maintain a project progress file:

PROJECT_PROGRESS.md

Update it regularly with:

Completed tasks.

Pending tasks.

Current errors.

Decisions made.

Next steps.

13. Final Deliverables

At the end, I expect:

A fully created Laravel 12 project.

A working MySQL database.

Complete migration files.

Complete database schema documentation.

ER diagram.

Authentication and role management.

All requested restaurant management modules.

Professional responsive dashboard.

Working CRUD functionality.

Proper validation and security.

Automated tests for important features.

README documentation.

PROJECT_PROGRESS.md.

A running local development server.

14. Most Important Final Instructions

Start by inspecting my environment and creating the Laravel project.

Do not simply tell me how to do these tasks. Perform them yourself using the available terminal and development tools.

Work step by step, but do not stop unnecessarily to ask me for approval for ordinary development decisions.

Make sensible professional decisions independently.

Never fabricate successful installation, database creation, migrations, tests, or server startup.

If you encounter a problem, troubleshoot it and try to resolve it.

If a task genuinely requires my input, ask one simple question and explain why it is necessary.

Your ultimate goal is to deliver a complete, working, professional Restaurant Management System that I can open in my browser and start using without needing to write any code myself.

Now begin with Phase 1: Inspect my development environment and start creating the project.


===============

VERY IMPORTANT:
Все надписи на UI-страницах сайта и на UI-страницах админ панели, а также комментарии в коде написаны на русском языке



Architecture:

MVC architecture

RESTful conventions where appropriate

Clean, modular, maintainable code

Reusable Blade components

Do not introduce React, Vue, Angular, Node.js frontend frameworks, or unnecessary technologies.

3. UI/UX Design Requirements

Create a premium, modern restaurant management dashboard.

The entire system must follow a consistent dark red and dark blue color combination.

Suggested colors:

Primary Dark Red: #8B0000

Secondary Dark Red: #A52A2A

Primary Dark Blue: #101B35

Secondary Dark Blue: #172747

Background: #F4F6FA

Card Background: #FFFFFF

Text: #263238

Success: #198754

Warning: #FFC107

Danger: #DC3545

Design requirements:

Professional admin dashboard.

Responsive sidebar navigation.

Top navigation bar.

Dashboard statistics cards.

Attractive charts and reports.

Modern tables with search, sorting, and pagination.

Professional forms with validation.

Modal dialogs where appropriate.

Toast notifications and confirmation dialogs.

Consistent typography and spacing.

Mobile, tablet, and desktop compatibility.

Attractive login and authentication pages.

Use dark blue for the primary navigation/sidebar and dark red for important buttons, highlights, and active elements.

The interface should look like a commercial restaurant management SaaS product, not a basic student project.

4. Main System Modules

Build the following modules with working CRUD functionality (Create, Read, Update, Delete).

A. Authentication and User Management

Secure login and logout.

User registration if enabled by administrator.

Forgot password and password reset.

User profile management.

Change password.

Role-based access control.

User management.

Roles and permissions.

Suggested roles:

Super Admin

Admin

Manager

Cashier

Waiter

Kitchen Staff

Restrict access to modules according to user permissions.

B. Dashboard

Create a comprehensive dashboard displaying:

Total sales today.

Total sales this month.

Total orders today.

Total customers.

Total menu items.

Total tables.

Pending orders.

Completed orders.

Cancelled orders.

Revenue overview.

Daily and monthly sales charts.

Recent orders.

Top-selling menu items.

Low-stock ingredient alerts.

Dashboard information must come from the actual database.

C. Restaurant Table Management

Add, edit, and delete restaurant tables.

Table number.

Table name.

Seating capacity.

Table location or section.

Table status.

Available, Occupied, Reserved, and Cleaning statuses.

Visual table layout.

Assign orders to tables.

Release tables after order completion.

D. Food Category Management

Create food categories.

Edit categories.

Delete categories.

Category name.

Category image.

Description.

Active/inactive status.

Examples:

Breakfast

Lunch

Dinner

Appetizers

Main Course

Desserts

Beverages

E. Menu Management

Add menu items.

Edit menu items.

Delete menu items.

Upload food images.

Item name.

Category.

Description.

Regular price.

Discounted price.

Availability status.

Featured items.

Preparation time.

F. Order Management

Build a complete restaurant ordering system.

Features:

Create new orders.

Select restaurant table.

Add multiple food items.

Update item quantities.

Remove items.

Add special instructions.

Calculate subtotal.

Apply discounts.

Calculate tax.

Calculate grand total.

Select payment method.

Order status management.

Order types:

Dine-in.

Takeaway.

Delivery.

Order statuses:

Pending.

Confirmed.

Preparing.

Ready.

Served.

Completed.

Cancelled.

Generate a unique order number for every order.

G. Kitchen Display System (KDS)

Create a dedicated kitchen interface.

Features:

Display incoming orders.

Show ordered food items and quantities.

Show special instructions.

Display order type and table number.

Update preparation status.

Mark orders as Preparing, Ready, and Completed.

Automatically reflect kitchen status changes in order management.

Use AJAX polling or another appropriate lightweight approach for automatic order updates.

H. Customer Management

Add customers.

Edit customers.

Delete customers.

Customer name.

Phone number.

Email address.

Address.

Order history.

Total spending.

Customer search.

I. Inventory Management

Create an ingredient-based inventory system.

Features:

Add ingredients.

Ingredient categories.

Units of measurement.

Current stock.

Minimum stock level.

Purchase price.

Supplier information.

Stock-in management.

Stock-out management.

Stock adjustment.

Low-stock notifications.

Inventory transaction history.

Where practical, connect menu items with their required ingredients so stock can be deducted automatically when orders are completed. Prevent duplicate stock deductions.

J. Supplier Management

Add suppliers.

Edit suppliers.

Delete suppliers.

Supplier contact details.

Address.

Email.

Phone.

Purchase history.

K. Purchase Management

Create purchase orders.

Select suppliers.

Add ingredients.

Enter quantities and purchase prices.

Calculate totals.

Update purchase status.

Increase inventory when purchases are received.

Maintain purchase history.

L. Reservation Management

Create reservations.

Select customers.

Select restaurant tables.

Reservation date.

Reservation time.

Number of guests.

Special requests.

Reservation status.

Confirm, cancel, and complete reservations.

Prevent overlapping confirmed reservations for the same table.

M. Payment Management

Record payments.

Multiple payment methods.

Cash.

Card.

Bank transfer.

Payment status.

Transaction reference.

Partial payments where appropriate.

Payment history.

Generate payment receipts.

Do not integrate real payment gateways without the necessary credentials and explicit authorization.

N. Expense Management

Add expenses.

Expense categories.

Expense date.

Description.

Amount.

Payment method.

Expense history.

Monthly expense reports.

O. Reports and Analytics

Create professional reports for:

Daily sales.

Weekly sales.

Monthly sales.

Yearly sales.

Order reports.

Product sales reports.

Category-wise sales.

Payment reports.

Customer reports.

Inventory reports.

Purchase reports.

Expense reports.

Profit and loss summaries.

Include date filters, search, charts, and export functionality (PDF and Excel where practical).

5. Database Design

Use MySQL and create a properly normalized relational database.

Before implementation:

Analyze all modules.

Design the complete database schema.

Identify primary keys and foreign keys.

Define relationships between tables.

Add appropriate indexes.

Apply unique constraints where needed.

Use decimal data types for monetary values.

Add timestamps and soft deletes where appropriate.

Maintain referential integrity.

Create Laravel migration files for all required tables.

Use Eloquent models and define all necessary relationships.

Include appropriate seeders and factories.

Create an initial Super Admin account through a seeder or another secure setup process. Never hardcode plaintext passwords.

Create a complete database schema documentation file:

database/SCHEMA.md

This file must contain:

All database tables.

Column names and data types.

Primary keys.

Foreign keys.

Indexes.

Relationships.

Short descriptions of each table.

Also create an ER diagram in Mermaid format:

database/ERD.md

6. Laravel Development Standards

Follow Laravel 12 best practices.

Requirements:

Use MVC architecture.

Use Form Request classes for validation.

Use middleware for authentication and authorization.

Use Eloquent ORM.

Use database transactions for critical operations.

Use service classes when business logic becomes complex.

Use named routes.

Use CSRF protection.

Use secure password hashing.

Protect against SQL injection and mass-assignment vulnerabilities.

Use proper exception handling.

Use pagination for large datasets.

Use reusable Blade layouts and components.

Keep controllers clean and organized.

Avoid duplicate code.

Use Laravel logging where appropriate.

7. Project Structure

Organize the application professionally.

Separate:

Controllers.

Models.

Middleware.

Requests.

Services.

Policies.

Migrations.

Seeders.

Blade layouts.

Blade components.

Module-specific views.

Public assets.

Use a consistent naming convention throughout the application.

8. AJAX and Interactive Functionality

Use jQuery and AJAX where appropriate.

Implement:

AJAX-based CRUD operations where useful.

Dynamic dropdowns.

Live order calculations.

Dynamic cart updates.

Search without full page reloads.

Confirmation dialogs.

Toast notifications.

Kitchen order updates.

Dashboard data refresh.

Ensure all AJAX requests have proper CSRF protection and server-side validation.

9. Installation and Environment Setup

You must perform the complete setup process.

First, inspect my computer and determine whether the following are installed:

PHP (compatible with Laravel 12).

Composer.

MySQL.

Required PHP extensions.

Laravel requirements.

Git (if available).

If something is missing, explain what is missing and install it if you have the necessary permissions and environment access.

Then:

Create a new Laravel 12 project.

Configure the .env file.

Create the MySQL database.

Configure database credentials.

Install all required dependencies.

Create all migrations.

Execute database migrations.

Run seeders.

Configure storage links.

Configure file upload directories and permissions.

Compile or prepare frontend assets as necessary.

Run Laravel cache/configuration checks.

Start the Laravel development server.

Use a sensible project directory name:

restaurant-management-system

Do not overwrite existing projects or databases without asking for permission.

If MySQL is not running or database credentials are unavailable, explain the exact action required from me.

10. Testing and Quality Assurance

After implementation, test the application.

Check:

Login and logout.

Role and permission restrictions.

Dashboard statistics.

Category CRUD.

Menu CRUD.

Table CRUD.

Order creation and calculations.

Kitchen order updates.

Customer management.

Inventory transactions.

Purchase management.

Reservations.

Payment recording.

Reports.

Validation errors.

Database relationships.

Responsive layouts.

Write automated tests for important business operations.

Fix all errors discovered during testing.

Do not claim a feature works unless you have actually tested it.

11. Documentation

Create a README.md containing:

Project overview.

Technology stack.

Installation instructions.

Database setup.

Environment configuration.

Migration commands.

Seeder commands.

Admin login instructions.

How to run the application.

Important project directories.

Troubleshooting guide.

Create a .env.example file without exposing real credentials.

12. Development Workflow

Work in the following phases:

Phase 1: Inspect the development environment and create the Laravel 12 project.

Phase 2: Design the database schema and create migrations, models, and relationships.

Phase 3: Implement authentication, roles, permissions, and the admin layout.

Phase 4: Implement the dashboard and core restaurant modules.

Phase 5: Implement orders, kitchen display, payments, and reservations.

Phase 6: Implement inventory, suppliers, purchases, and expenses.

Phase 7: Implement reports and analytics.

Phase 8: Implement testing, fix bugs, and improve UI/UX.

Phase 9: Complete documentation and run the application.

Complete each phase before moving to the next.

Maintain a project progress file:

PROJECT_PROGRESS.md

Update it regularly with:

Completed tasks.

Pending tasks.

Current errors.

Decisions made.

Next steps.

13. Final Deliverables

At the end, I expect:

A fully created Laravel 12 project.

A working MySQL database.

Complete migration files.

Complete database schema documentation.

ER diagram.

Authentication and role management.

All requested restaurant management modules.

Professional responsive dashboard.

Working CRUD functionality.

Proper validation and security.

Automated tests for important features.

README documentation.

PROJECT_PROGRESS.md.

A running local development server.

14. Most Important Final Instructions

Start by inspecting my environment and creating the Laravel project.

Do not simply tell me how to do these tasks. Perform them yourself using the available terminal and development tools.

Work step by step, but do not stop unnecessarily to ask me for approval for ordinary development decisions.

Make sensible professional decisions independently.

Never fabricate successful installation, database creation, migrations, tests, or server startup.

If you encounter a problem, troubleshoot it and try to resolve it.

If a task genuinely requires my input, ask one simple question and explain why it is necessary.

Your ultimate goal is to deliver a complete, working, professional Restaurant Management System that I can open in my browser and start using without needing to write any code myself.

Now begin with Phase 1: Inspect my development environment and start creating the project.


===============

VERY IMPORTANT:
