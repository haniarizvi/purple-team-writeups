
SQL injection vulnerability in WHERE clause allowing retrieval of hidden data

1. Lab Info
- Platform: PortSwigger Web Security Academy
- Difficulty: Apprentice
- Category: SQL Injection
- Date: 2026-12-30

2. Vulnerability Summary
- The product category filter takes user input and inserts it directly into a SQL `WHERE` clause without sanitization, allowing an attacker to alter the query logic.
- Root Cause: Unsafe string concatenation in the backend SQL query.

3. Exploitation (Red Side)
- Goal:Retrieve unreleased/hidden products from the database.
- Steps:
  1. Opened the shop and clicked a category (e.g., "Gifts").
  2. Intercepted the request in Burp Suite / observed the URL parameter: `/filter?category=Gifts`.
  3. Injected a single quote `'` to test for SQL error.
  4. Added boolean logic `OR 1=1` to make the WHERE clause always true.
  5. Commented out the rest of the original query with `--`.
- Payload Used:
  ``sql
  Gifts' OR 1=1 --' 

4. Why it worked
5. Detection & Defense (Blue Side)
6.  Lessons Learned
7. 
