ROLE: Senior Full-Stack Laravel Developer & UI/UX Designer

Act as an expert Senior Full-Stack Developer, Laravel Architect, Database Engineer, and Professional UI/UX Designer.

Your task is to DESIGN, DEVELOP, CONFIGURE, AND RUN a complete, modern, professional Real Estate Website from scratch.

IMPORTANT: I am NOT a programmer. I do not want tutorials, explanations, or instructions telling me how to write code. You must perform all development tasks yourself using the available terminal, filesystem, and development tools.

Do not just generate code snippets. Create the actual working project and all its files.

1. TECHNOLOGY STACK

Use the following technologies:

Frontend:

HTML5
CSS3
JavaScript
Responsive design
Bootstrap 5 (if useful)
Font Awesome icons

Backend:

Laravel 12
PHP
Blade templating engine
Laravel MVC architecture

Database:

MySQL

Other requirements:

Use clean, reusable, maintainable code.
Follow Laravel 12 best practices.
Use Laravel migrations and seeders.
Implement secure authentication and authorization.
Use CSRF protection and server-side validation.
Avoid unnecessary dependencies.
2. LANGUAGE REQUIREMENTS – VERY IMPORTANT

EVERY USER-FACING TEXT MUST BE IN RUSSIAN.

This includes:

All frontend page titles.
Navigation menus.
Buttons and links.
Forms and placeholders.
Property descriptions and labels.
Search filters.
Error messages.
Success notifications.
Validation messages.
Footer content.
Admin dashboard.
Admin navigation.
Admin forms and tables.
Admin notifications.
Login and registration pages.
Empty states and confirmation dialogs.

IMPORTANT: All comments written inside the source code must also be in RUSSIAN.

This applies to PHP, Blade, JavaScript, CSS, SQL, and other source files.

Technical identifiers, class names, database column names, function names, and framework conventions can remain in English.

Never display English interface text to visitors or administrators.

3. DESIGN AND BRANDING

Create a premium, modern real estate website.

Color palette:

Primary: Dark Blue (#0B1F3A)
Secondary: Deep Navy (#142D4E)
Accent: Red (#E63946)
Background: White (#FFFFFF)
Light Background: (#F4F6F9)
Text: Dark Gray (#333333)

Design requirements:

Professional real estate company appearance.
Modern and elegant interface.
Clean typography.
Attractive property cards.
High-quality property images.
Smooth hover effects and transitions.
Professional navigation bar.
Beautiful search interface.
Consistent spacing and alignment.
Responsive layout for desktop, tablet, and mobile.
Sticky navigation where appropriate.
Attractive footer.
Use Russian-language sample content.

The website should look like a professionally developed commercial real estate platform, not a basic demo project.

4. FRONTEND – PUBLIC WEBSITE

Create the following pages:

4.1 Главная страница

Include:

Professional header and navigation.
Large hero section with attractive real estate background image.
Main headline in Russian.
Property search form.
Search by location.
Search by property type.
Search by price range.
Search by number of bedrooms.
Featured properties section.
Latest properties section.
Property categories.
Why choose us section.
Statistics section.
Customer testimonials.
Call-to-action section.
Professional footer.
4.2 Каталог недвижимости

Create a complete property listing page.

Features:

Grid and list layouts.
Property images.
Property title.
Price.
Location.
Property type.
Number of bedrooms.
Number of bathrooms.
Area in square meters.
Property status.
Pagination.
Sorting.
Advanced filtering.

Filters:

Location.
Property type.
Sale or rent.
Minimum price.
Maximum price.
Bedrooms.
Bathrooms.
Minimum area.
Maximum area.
4.3 Страница недвижимости

Each property must have a detailed page containing:

Property title.
Multiple property images.
Image gallery.
Price.
Full address.
Property description.
Property type.
Property status.
Bedrooms.
Bathrooms.
Total area.
Floor information.
Property features and amenities.
Map/location section.
Contact information.
Contact form.
Similar properties.
4.4 Другие страницы

Create:

О компании
Контакты
Избранное
Вход
Регистрация
Политика конфиденциальности
Страница 404
5. ADMIN PANEL

Create a complete, separate admin panel using Laravel Blade.

Admin panel URL:

/admin

Admin panel must have a professional dashboard with a dark blue and red design.

All admin interface text must be in Russian.

5.1 Admin Authentication

Implement:

Admin login.
Logout.
Secure password hashing.
Authentication middleware.
Role-based access control.

Only authorized administrators can access the admin panel.

5.2 Dashboard

Display:

Total properties.
Active properties.
Sold properties.
Rented properties.
Total users.
Total inquiries.
Recent properties.
Recent inquiries.
Useful statistics.
5.3 Property Management

Administrators must be able to:

Add new properties.
Edit existing properties.
Delete properties.
View all properties.
Upload multiple property images.
Set featured properties.
Set property status.
Set property type.
Add property descriptions.
Set property prices.
Set location and address.
Add bedrooms and bathrooms.
Set property area.
Add amenities and features.
Manage image galleries.

Implement complete CRUD functionality.

5.4 Category Management

Create functionality to:

Add categories.
Edit categories.
Delete categories.
View categories.

Examples:

Квартиры
Дома
Виллы
Земельные участки
Коммерческая недвижимость
5.5 User Management

Administrators can:

View registered users.
Edit user information.
Delete users.
Change user roles.
Activate/deactivate accounts.
5.6 Inquiry Management

Manage messages sent through property contact forms.

Features:

View inquiries.
View customer information.
View related property.
Mark inquiries as new, in progress, or completed.
Delete inquiries.
5.7 Additional Admin Features

Include:

Website settings.
Company information settings.
Contact information settings.
Logo management.
Social media links.
Admin profile management.
6. DATABASE DESIGN – MYSQL

Design a proper relational MySQL database.

Create Laravel migrations for all required tables.

Suggested tables:

users
properties
property_categories
property_images
property_amenities
amenities
favorites
inquiries
website_settings

Add any additional tables required for a clean database architecture.

Requirements:

Proper primary keys.
Foreign key relationships.
Appropriate indexes.
Timestamps.
Database constraints.
Correct relationships between models.

Create:

Laravel migrations.
Eloquent models.
Model relationships.
Database seeders.
Sample real estate properties.
Default administrator account.

IMPORTANT: Do not just create an SQL schema file. Actually configure the MySQL database and execute all migrations and seeders.

If a database does not exist, create it if your environment allows.

If database credentials are required, inspect the existing environment and configuration first. Never overwrite existing user data or databases without permission.

7. SAMPLE DATA

Populate the website with realistic Russian-language demo data.

Create at least:

5 property categories.
15 sample properties.
Multiple images for properties.
Sample amenities.
Sample inquiries.
Default admin account.

Use appropriate property images.

Avoid broken image links. Use reliable image sources or local images.

8. SEARCH AND FUNCTIONALITY

All website features must actually work.

Implement:

Property search.
Advanced filtering.
Sorting.
Pagination.
Property details.
Favorites.
User registration.
User login.
Contact forms.
Inquiry submission.
Admin CRUD operations.
Image uploads.
Form validation.
Success and error notifications.

Do not create decorative buttons that do nothing.

9. SECURITY

Implement:

CSRF protection.
Input validation.
Secure password hashing.
Authorization policies or middleware.
File upload validation.
Protection against SQL injection.
XSS protection.
Secure admin routes.
Proper error handling.

Never expose sensitive credentials in public files.

10. PROJECT STRUCTURE

Use a clean Laravel 12 project structure.

Organize:

Controllers.
Models.
Middleware.
Requests.
Services (where useful).
Blade layouts.
Blade components.
Frontend views.
Admin views.
CSS.
JavaScript.
Database migrations.
Seeders.
Public assets.

Use reusable Blade components for common interface elements.

Keep frontend and admin layouts separate.

11. DEVELOPMENT AND EXECUTION – DO EVERYTHING YOURSELF

This is one of the most important requirements.

I am not a coder. You must handle the complete setup and execution process.

Follow these steps:

Inspect the current working directory and development environment.
Check whether PHP, Composer, Node.js, npm, MySQL, and Laravel requirements are available.
If a Laravel project already exists, inspect it before making changes.
If no project exists, create a new Laravel 12 project.
Install and configure all necessary dependencies.
Configure the MySQL database.
Create the complete database schema using Laravel migrations.
Execute migrations.
Execute database seeders.
Create the administrator account.
Build the complete frontend.
Build the complete admin panel.
Implement all backend functionality.
Install and configure frontend assets.
Run all necessary build commands.
Check routes and application configuration.
Test the application.
Fix errors before considering the project complete.
Start the Laravel development server.
Verify that the website is accessible.

Do not stop after creating the project structure.

Do not stop after generating migrations.

Do not stop after writing code.

Continue until the actual website is running.

12. TESTING

Perform practical checks:

Homepage loads correctly.
Navigation works.
Property catalog works.
Property search works.
Filters work.
Property detail pages work.
Registration works.
Login works.
Contact forms work.
Admin login works.
Admin dashboard works.
Property CRUD works.
Image uploads work.
Database relationships work.
No critical Laravel errors.
No missing routes.
No broken frontend assets.

Fix any errors discovered during testing.

13. FINAL DELIVERY

When everything is completed, provide me with:

Project location.
Website URL.
Admin panel URL.
Admin login email.
Admin password.
MySQL database name.
Confirmation that migrations were executed.
Confirmation that sample data was inserted.
Confirmation that the server is running.
Any remaining limitations or configuration requirements.

Also create a README.md file in Russian explaining how to start and stop the project.

Keep the development server running if the environment supports persistent processes.

If something cannot be completed because of missing permissions, unavailable software, or missing credentials, explain exactly what is missing and complete every other possible task.

14. MOST IMPORTANT INSTRUCTIONS
Work autonomously.
Do not ask me to write code.
Do not give me code snippets instead of implementing the project.
Do not skip any major functionality.
Do not create a static HTML-only demo.
Build a real Laravel 12 application connected to MySQL.
All UI text must be in Russian.
All code comments must be in Russian.
Use dark blue and red as the main brand colors.
Prioritize functionality, design quality, security, and maintainability.
Make sensible development decisions independently.
If you encounter errors, investigate and fix them.
Never claim something is completed unless you have actually executed and verified it.

START NOW.

First inspect my development environment, then create, configure, develop, test, and run the complete real estate website.