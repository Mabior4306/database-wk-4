# Advanced SQL Queries and Aggregations Assignment

## Overview
This assignment focuses on using advanced SQL queries, including aggregate functions, grouping, ordering, and filtering results.

## Assignment Questions and Solutions

### Question 1
**Task:** Show the total payment amount for each payment date from the `payments` table, sorted by payment date in descending order, showing only the top 5 latest dates.

**SQL Query:**
```sql
SELECT paymentDate, SUM(amount) AS total_amount
FROM payments
GROUP BY paymentDate
ORDER BY paymentDate DESC
LIMIT 5;
```

### Question 2
**Task:** Find the average credit limit of each customer from the `customers` table, grouped by customer name and country.

**SQL Query:**
```sql
SELECT customerName, country, AVG(creditLimit) AS avg_credit_limit
FROM customers
GROUP BY customerName, country;
```

### Question 3
**Task:** Find the total price of products ordered from the `orderdetails` table, grouped by product code and quantity ordered.

**SQL Query:**
```sql
SELECT productCode, quantityOrdered, SUM(priceEach * quantityOrdered) AS total_price
FROM orderdetails
GROUP BY productCode, quantityOrdered;
```

### Question 4
**Task:** Find the highest payment amount for each check number from the `payments` table.

**SQL Query:**
```sql
SELECT checkNumber, MAX(amount) AS highest_amount
FROM payments
GROUP BY checkNumber;
```

## Submission Instructions
- Save all queries in `answers.sql`.
- Test your queries in your SQL environment before submission.
- Submit both `answers.sql` and this `README.md` for review.

## Notes
- Use comments in SQL queries to explain your approach if necessary.
- Ensure correct use of aggregation functions and grouping clauses.