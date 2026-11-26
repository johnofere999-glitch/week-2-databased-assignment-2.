Week 2 Assignment: Introduction to SQL (sales Database)

Overview

This repository contains my Week 2 SQL assignment, demonstrating how to retrieve, filter, sort, and limit data from the sales relational database using core SQL query clauses (SELECT, FROM, WHERE, ORDER BY, and LIMIT).

Repository Structure

week-2-database-assignment/
├── answers.sql
└── README.md


Database Setup

Before running the queries in answers.sql, ensure the sales database and its sample records are imported into your local MySQL server:

SHOW DATABASES;
USE sales;


Questions & Queries Covered

Question 1: Retrieve Payment Information

Selects checkNumber, paymentDate, and amount from the payments table.

Question 2: Find Orders in Process

Retrieves orderDate, requiredDate, and status from orders filtered by status = 'In Process', sorted by orderDate in descending order.

Question 3: Find Sales Representatives

Retrieves firstName, lastName, and email from employees filtered by jobTitle = 'Sales Rep', sorted by employeeNumber in descending order.

Question 4: Retrieve Office Information

Retrieves all columns and records (SELECT *) from the offices table.

Question 5: Retrieve the Five Cheapest Products

Retrieves productName and quantityInStock from products, sorted by buyPrice in ascending order and restricted to 5 results using LIMIT 5.

How to Run answers.sql

Option 1: Using the Terminal

Clone this repository:

git clone https://github.com/<your-username>/week-2-database-assignment.git
cd week-2-database-assignment


Execute the SQL script against your local MySQL server:

mysql -u root -p < answers.sql


Option 2: Using MySQL Workbench

Open MySQL Workbench and connect to your local MySQL server.

Go to File > Open SQL Script... and select answers.sql.

Click the Execute (lightning bolt) icon to run all queries.
