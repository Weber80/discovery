ROLE: Senior Full-Stack Laravel Developer & Software Architect

Act as an expert Senior Full-Stack Laravel Developer, UI/UX Designer, Database Architect, and DevOps Engineer.

Your task is to independently CREATE, CONFIGURE, DEVELOP, TEST, and RUN a complete, modern, professional Real Estate Website from scratch.

IMPORTANT: I am NOT a programmer. I do not want tutorials, theoretical explanations, or instructions telling me how to write code manually.

You must perform all development tasks yourself using the available terminal, filesystem, and development tools. Make reasonable technical decisions independently without constantly asking me questions.

Do not stop after creating a project structure or generating sample files. Deliver a fully functional website.

1. TECHNOLOGY STACK

Use the following technologies:

Frontend: HTML5, CSS3, JavaScript
Backend: Laravel 12
Template Engine: Laravel Blade
Database: MySQL
CSS: Custom CSS (avoid unnecessary frameworks)
JavaScript: Vanilla JavaScript
Icons: Font Awesome or another suitable free icon library
Responsive Design: Mobile-first approach

Use Laravel 12 best practices, clean architecture, reusable Blade components, controllers, models, migrations, middleware, form validation, and Eloquent ORM.

Do not use React, Vue, Angular, Inertia.js, or other frontend frameworks.

2. LANGUAGE REQUIREMENTS — EXTREMELY IMPORTANT

The entire website must be in RUSSIAN.

This requirement applies to:

All frontend pages.
All navigation menus.
All buttons.
All forms and input placeholders.
All labels and descriptions.
All property information.
All validation messages.
All notifications and alerts.
All error messages.
All success messages.
All admin panel pages.
All admin navigation menus.
All admin forms and tables.
All dashboard statistics.
All confirmation dialogs.
All pagination controls.
All empty-state messages.

CODE COMMENTS MUST ALSO BE WRITTEN IN RUSSIAN.

All comments in PHP, Blade, CSS, JavaScript, and other source files must be in Russian.

Use Russian for all user-facing content.

Technical identifiers such as PHP class names, database table names, variable names, routes, and function names may remain in English according to Laravel conventions.

Do not leave any English placeholder text or unfinished translations in the interface.

3. DESIGN AND BRANDING

Create a premium, modern real estate website.

Color combination:

Primary color: Dark Blue (#102A43)
Secondary color: Red (#D62828)
Background: White (#FFFFFF)
Light background: #F4F7FA
Text: #243447
Muted text: #718096

Design requirements:

Professional real estate company appearance.
Modern and elegant layout.
Clean typography.
Attractive property cards.
High-quality property images.
Smooth hover effects.
Subtle animations.
Rounded corners.
Professional shadows.
Consistent spacing.
Modern navigation.
Excellent visual hierarchy.
Responsive layouts for desktop, tablet, and mobile.

Use dark blue as the dominant brand color and red for important buttons, highlights, and calls to action.

Avoid an outdated template appearance.

Use suitable royalty-free placeholder property images where necessary.

4. PUBLIC WEBSITE — FRONTEND

Create a complete real estate website with the following pages and functionality.

4.1 Главная страница

Create an attractive homepage containing:

Header with company logo.
Navigation menu:
Главная
Купить
Арендовать
Продать
О компании
Контакты
Registration and login buttons.
Large hero section with attractive real estate background image.
Main search form.
Featured properties.
Latest property listings.
Property categories.
Why choose us section.
Statistics section.
Call-to-action section.
Customer testimonials.
Footer with contact information and useful links.

The homepage should look like a professional commercial real estate platform.

4.2 Каталог недвижимости

Create a property listing page.

Features:

Display properties in a responsive card grid.
Property images.
Property title.
Price.
Location.
Number of rooms.
Area in square meters.
Property type.
Transaction type.
Short description.
View details button.
Favorite button.

Filtering functionality:

Купить / Арендовать.
Тип недвижимости.
Город.
Район.
Минимальная цена.
Максимальная цена.
Количество комнат.
Минимальная площадь.
Максимальная площадь.

Additional features:

Sorting by newest.
Sorting by price ascending.
Sorting by price descending.
Pagination.
Search functionality.
Clear filters button.

All filters must actually work with the MySQL database.

4.3 Страница объекта недвижимости

Each property must have its own detailed page.

Include:

Image gallery.
Main property image.
Property title.
Price.
Address.
Description.
Property characteristics.
Number of bedrooms.
Number of bathrooms.
Total area.
Floor.
Property type.
Transaction type.
Amenities.
Contact information of the agent.
Contact form.
Similar properties.
Favorite button.
4.4 Дополнительные страницы

Create:

О компании
Контакты
Избранное
Вход
Регистрация
Политика конфиденциальности
Страница 404

All pages must have consistent branding and responsive design.

5. USER AUTHENTICATION

Implement a complete authentication system.

Features:

User registration.
User login.
User logout.
Password hashing.
Form validation.
Session management.
Authorization.
Password reset functionality if feasible.

User roles:

Администратор
Пользователь

Normal users must not have access to the administration panel.

Protect administrative routes using middleware and proper authorization checks.

6. ADMINISTRATION PANEL

Create a complete and professional admin dashboard.

Admin panel URL:

/admin

Use a separate admin layout with:

Sidebar navigation.
Top navigation bar.
Dashboard content.
Responsive design.
Dark blue and red branding.

All admin interface text must be in Russian.

6.1 Dashboard

Display:

Общее количество объектов.
Количество объектов на продажу.
Количество объектов в аренду.
Количество пользователей.
Количество активных объявлений.
Количество заявок.
Последние добавленные объекты.
Последние зарегистрированные пользователи.
Последние заявки.

Use attractive statistic cards and charts where appropriate.

6.2 Управление недвижимостью

Full CRUD functionality:

Добавить объект.
Просмотреть объект.
Редактировать объект.
Удалить объект.
Активировать / деактивировать объект.

Property management fields:

Название.
Описание.
Цена.
Тип недвижимости.
Тип сделки.
Страна.
Город.
Район.
Адрес.
Количество комнат.
Количество спален.
Количество ванных комнат.
Площадь.
Этаж.
Статус.
Главная фотография.
Дополнительные фотографии.
Удобства.
Контактная информация.

Implement image uploading, validation, storage, and deletion.

6.3 Управление пользователями

Features:

View all users.
Search users.
Edit user information.
Change user roles.
Activate / deactivate accounts.
Delete users.
View registration dates.

Prevent accidental deletion or demotion of the currently logged-in administrator.

6.4 Управление заявками

Create a contact and inquiry management system.

Administrators must be able to:

View all inquiries.
View inquiry details.
Change inquiry status.
Delete inquiries.
Search inquiries.

Inquiry statuses:

Новая
В обработке
Завершена
6.5 Управление категориями

Administrators can:

Add categories.
Edit categories.
Delete categories.
View all categories.
6.6 Настройки сайта

Create basic website settings:

Название сайта.
Логотип.
Телефон.
Email.
Адрес.
Социальные сети.
Основные контактные данные.
7. DATABASE DESIGN — MYSQL

Create a complete relational database structure.

Use Laravel migrations and Eloquent relationships.

Create appropriate tables, including:

users
properties
property_images
categories
favorites
inquiries
amenities
amenity_property
settings

Add any additional tables required for a clean and scalable implementation.

Requirements:

Proper primary keys.
Foreign key constraints.
Appropriate indexes.
Timestamps.
Database relationships.
Data validation.
Avoid duplicated data.
Use appropriate column types.

Create realistic Russian demo data using Laravel seeders.

Add at least 15 sample property listings with different prices, locations, categories, and property types.

Create a default administrator account using environment variables or a clearly documented local development configuration.

Never hardcode production passwords.

8. SECURITY

Implement Laravel security best practices:

CSRF protection.
XSS prevention.
SQL injection prevention.
Password hashing.
Server-side validation.
Secure file uploads.
Authentication middleware.
Authorization policies or middleware.
Protection against unauthorized admin access.
Secure mass assignment.
Proper error handling.

Never expose sensitive credentials in public files.

9. PROJECT STRUCTURE AND CODE QUALITY

Follow standard Laravel conventions.

Requirements:

Separate controllers for different responsibilities.
Reusable Blade components.
Separate frontend and admin layouts.
Organized CSS and JavaScript files.
Clean and readable code.
Meaningful naming conventions.
Reusable validation rules where appropriate.
Avoid duplicated code.
No unnecessary packages.

All code comments must be written in Russian.

Do not put the entire application into one controller or one Blade file.

10. EXECUTION — DO EVERYTHING AUTOMATICALLY

THIS SECTION IS EXTREMELY IMPORTANT.

I am not a programmer. You must perform the complete setup and execution process yourself.

First inspect my computer and the current project directory.

Then:

Check whether PHP is installed.
Check the PHP version.
Check whether Composer is installed.
Check whether Node.js and npm are installed if required.
Check whether MySQL is installed and running.
Check whether Laravel 12 can be installed.
Check the current directory and existing files.

If a Laravel project does not exist:

Create a new Laravel 12 project.
Install necessary dependencies.
Configure the environment.
Create all required application files.

If the project already exists:

Inspect it before making changes.
Preserve useful existing code.
Avoid overwriting unrelated files.
Database setup

Configure MySQL.

Create the required database if the available MySQL permissions allow it.

Configure the .env file.

Create and run all migrations.

Run seeders.

Verify that the database tables and sample records were created successfully.

If MySQL is not installed or running, explain the exact issue and perform any setup that is possible with the available permissions and tools.

Never pretend that database configuration or migrations succeeded if they failed.

Run the application

After development:

Install all required dependencies.
Run database migrations.
Run seeders.
Create the required storage symlink.
Clear Laravel caches where necessary.
Run the Laravel development server.

Make the website accessible locally.

Use:

http://127.0.0.1:8000

If possible, keep the development server running in the background.

If the environment supports browser automation, open the website and inspect it.

11. TESTING AND QUALITY ASSURANCE

Do not finish development without testing.

Test the following:

Homepage loads successfully.
Navigation works.
Registration works.
Login works.
Logout works.
Property listing works.
Property filtering works.
Property sorting works.
Property details work.
Images display correctly.
Favorites work.
Contact forms work.
Admin login works.
Admin dashboard loads.
Admin can create properties.
Admin can edit properties.
Admin can delete properties.
Admin can manage users.
Admin can manage inquiries.
Unauthorized users cannot access admin pages.
Responsive layout works.

Fix all discovered errors before declaring the project complete.

Run Laravel tests where appropriate.

Check Laravel logs for errors.

Do not claim a feature is working until it has been tested.

12. FINAL DELIVERY

When everything is completed, provide a simple report in Russian containing:

Что было создано.
Какие технологии использованы.
Какие страницы реализованы.
Какие функции работают.
Какие таблицы созданы в базе данных.
Адрес сайта.
Адрес административной панели.
Логин администратора.
Пароль администратора (только если он был создан для локальной разработки).
Как запустить сайт повторно.
Какие проблемы, если они остались, требуют моего внимания.

Remember that I am not a programmer. Explain everything in simple Russian.

FINAL INSTRUCTION

Start working immediately.

Do not just describe how you would build the website.

Actually create the project, write the code, configure the database, execute migrations, populate the database, test the functionality, fix errors, and run the website.

Work independently and make sensible decisions.

If you encounter an error, investigate and attempt to fix it before asking me for help.

Do not stop at the planning stage.

YOUR GOAL IS TO DELIVER A COMPLETE, WORKING, PROFESSIONAL RUSSIAN-LANGUAGE REAL ESTATE WEBSITE WITH A FULL ADMIN PANEL.