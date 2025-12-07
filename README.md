📚 Bookstore SQL Analysis Project
📌 Overview

This project focuses on designing and analyzing a Bookstore Management System using SQL (PostgreSQL).
It includes data modeling, importing CSV datasets, and writing queries to generate meaningful business insights related to sales, customers, and inventory.

🗂️ Project Structure

Books Table – Stores book details (title, author, genre, price, stock)

Customers Table – Stores customer information (name, contact, location)

Orders Table – Records all customer orders (date, quantity, amount)

🛠️ Technologies Used

PostgreSQL

SQL (DDL, DML, Joins, Aggregations)

CSV Data Import using COPY command

📥 Data Import

The project imports data from CSV files into PostgreSQL using:

COPY Books(Book_ID, Title, Author, Genre, Published_Year, Price, Stock)
FROM 'Books.csv' CSV HEADER;

COPY Customers(Customer_ID, Name, Email, Phone, City, Country)
FROM 'Customers.csv' CSV HEADER;

COPY Orders(Order_ID, Customer_ID, Book_ID, Order_Date, Quantity, Total_Amount)
FROM 'Orders.csv' CSV HEADER;

🔍 SQL Tasks & Insights
✅ Basic Queries

✔ Retrieve books by genre
✔ Find books published after a specific year
✔ List customers by country
✔ Filter orders by date
✔ Calculate total stock
✔ Identify most expensive / lowest-stock book

🔎 Advanced Analysis

✔ Total books sold per genre
✔ Average price for selected genres
✔ Customers with repeat orders
✔ Most frequently ordered book
✔ Top 3 expensive books from specific genres
✔ Sales by author
✔ Cities of customers who spent above a threshold
✔ Customer with the highest total spending
✔ Remaining stock after fulfilling orders

📊 Key Learnings

Database design & table relationships

Data cleaning and importing

Writing analytical SQL queries

Using JOIN, GROUP BY, HAVING, ORDER BY effectively

Real-world retail insights using SQL

📁 Files Included

SQL Script: All table creation, data import, and queries

CSV Files: Books, Customers, Orders (if included)

README.md: Project documentation

🤝 Contributing

Feel free to fork the repository, suggest improvements, or add new analytical queries!

📬 Contact

If you’d like to collaborate or share feedback, connect with me on LinkedIn.
