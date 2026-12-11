# Apartment Visitor Management System

A PHP and MySQLi application for recording and reviewing visitor activity at an apartment or other managed site. The repository includes the administrator interface, database schema, and bundled frontend assets.

## Technologies
- PHP with MySQLi
- SQL (MySQL)
- HTML
- CSS
- JavaScript
- MySQL

## Features
- Dashboard with visitor activity summaries
- Create and manage visitor records and visitor passes
- Search visitor records
- Generate visitor and pass reports for date ranges
- Administrator profile and password-management pages

## Requirements
- Apache with PHP
- MySQL
- PHP MySQLi extension

XAMPP, WAMP, or an equivalent local PHP/MySQL stack can provide these services.

## Installation
1. Copy the `avms/` directory into your web server's document root.
2. Create a MySQL database named `avmsdb`.
3. Import [`SQL File/avmsdb.sql`](SQL%20File/avmsdb.sql) into that database.
4. Configure the database connection in `avms/includes/dbconnection.php`.
5. Open `http://localhost/avms/` in a browser.

Use local development credentials in the configuration file. Do not commit production database credentials or real user data.