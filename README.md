# Product Expiry and Inventory Management System

## About the Project

The Product Expiry and Inventory Management System is a web-based application developed to simplify product inventory management and help businesses keep track of their stock and product expiry dates.

Managing inventory manually can be time-consuming, especially when dealing with multiple products, suppliers, and stock records. This project aims to provide a centralized platform where administrators can manage products, monitor stock, maintain sales records, and keep track of expiry-related information.

The application brings together essential inventory management operations in one place, making the overall process more organized and efficient.

## Key Features

Based on the available project files, the application includes modules for:

- **Product Management:** Add and manage product information.
- **Category Management:** Organize products into categories.
- **Stock Management:** Maintain and manage stock records.
- **Sales Management:** Handle sales-related records.
- **Supplier Management:** Maintain supplier information.
- **Admin Management:** Manage administrative records.
- **Activity Logs:** Maintain application activity records.
- **Database Backup:** Includes database backup-related functionality.
- **User Management:** Includes user activation, deactivation, and password management files.

## Technologies Used

- PHP
- MySQL (database folder present; verify database configuration)
- HTML
- CSS
- JavaScript
- Bootstrap / Additional UI libraries (if included in the project)

## Project Structure

```text
product-expiry-management-system/
│
├── database/       # Database-related files
├── db/             # Database resources
├── dist/           # Frontend distribution assets
├── docs/           # Documentation
├── images/         # Image resources
├── plugins/        # Application plugins
├── search/         # Search-related files
├── uploadImage/    # Uploaded product images
├── vendor/         # Third-party dependencies
│
├── add-product.php
├── add-category.php
├── add-stock.php
├── add-sales.php
├── add-supplier.php
├── activity-log.php
├── backup.php
└── README.md
```

## Installation and Setup

1. Clone or download this repository.
2. Install XAMPP or another PHP and MySQL local development environment.
3. Copy the project folder into the `htdocs` directory.
4. Start Apache and MySQL.
5. Open phpMyAdmin in your browser.
6. Import the database file provided in the project.
7. Configure the database connection using your local database credentials.
8. Open the application in your browser:

```text
http://localhost/product-expiry-management-system/
```

Note: Update the URL according to your actual project folder name and configure the database connection before running the application.

## Learning Outcomes

Working on this project provides practical experience in:

- Developing dynamic web applications using PHP.
- Integrating PHP applications with databases.
- Implementing inventory management operations.
- Organizing product, supplier, and sales information.
- Understanding database-driven application development.
- Structuring and maintaining a multi-module web application.

## Author

**Shivam Yelnare**

B.Tech – Computer Science and Engineering

GitHub: [@shivamyelnare](https://github.com/shivamyelnare)
