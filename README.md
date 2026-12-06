SQLite Order Data Queries

Project Overview

This project demonstrates database creation and SQL query operations using Python and SQLite.

An Orders table is created, and 8 sample records are inserted. Different SQL queries are executed to retrieve information based on specific conditions.

Technologies Used

- Python
- SQLite
- SQLite3 Library
- SQL

Database Structure

The project uses an "Orders" table with the following columns:

- OrderID
- Customer
- City
- Category
- Sales
- Quantity
- OrderDate

Operations Performed

1. Created an SQLite database.
2. Created the Orders table.
3. Inserted 8 sample records using "executemany()".
4. Retrieved orders based on city using "WHERE".
5. Filtered sales greater than 10,000.
6. Selected multiple categories using "IN".
7. Filtered orders from multiple cities using "IN".
8. Retrieved sales within a specific range using "BETWEEN".
9. Filtered orders based on a date range.
10. Used "LIKE" for pattern matching in customer names and city names.

SQL Concepts Learned

- CREATE TABLE
- INSERT INTO
- SELECT
- WHERE
- IN
- BETWEEN
- LIKE

Learning Outcomes

- Understood SQLite database connectivity with Python.
- Learned how to create tables and insert records.
- Practised SQL filtering operations.
- Improved understanding of database querying.

Conclusion

This project provided practical experience in working with SQLite databases and executing SQL queries using Python. It helped strengthen my understanding of database management and data retrieval operations.

Author

Created as part of my internship task.
