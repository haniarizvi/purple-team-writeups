
SQL injection vulnerability in WHERE clause allowing retrieval of hidden data

1. Lab Info
- Platform: PortSwigger Web Security Academy
- Difficulty: Apprentice
- Category: SQL Injection
- Date: 2026-12-30

2. Vulnerability Summary
The product category filter was vulnerable to SQL Injection because user input was directly inserted into the SQL WHERE clause without proper validation.

This allowed an attacker to manipulate the original database query and potentially access products that were not normally displayed.

Root Cause: Unsafe SQL query construction through string concatenation instead of parameterized queries.

3. Exploitation (Red Team)
Goal: Retrieve hidden or unreleased products from the database.

Steps:
1. Opened PortSwigger Web Security Academy shop and selected a category (e.g., Gifts).
2. Intercepted the request using Burp Suite.
3. Identified the URL parameter: /filter?category=Gifts.
4. Injected a single quote (') to test for SQL errors.
5. Added Boolean logic OR 1=1 to manipulate the query.
6. Used -- to comment out the remaining SQL statement.
Payload Used:
Gifts' OR 1=1 --'


4. Why It Worked
The vulnerability worked because the application directly combined user input with its SQL query.
- Single quote ('): Attempts to close the original SQL string.
- OR 1=1: Adds a condition that always evaluates to TRUE.
- Comment (--): Attempts to ignore the remaining SQL statement.
As a result, the original category restriction could be bypassed, allowing additional database records to be retrieved.

5. Detection & Defense (Blue Team)

Detection (What traces to look for):
- Web server access logs: The request appears in the query string as
  `/filter?category=Gifts%27%20OR%201=1%20--%27` — note the URL-encoded single quote (`%27`), spaces (`%20`), and SQL comment (`--`).
- WAF / SIEM rule idea: Alert when a GET parameter contains a single quote followed by boolean logic (`OR 1=1`) and a SQL comment sequence (`--`, `#`, `/*`).
- Application logs: SQL error messages or unexpected database responses.
- Anomaly signal: A single category filter request returning far more rows than normal.

Remediation (How to fix it):
- Use **parameterized queries (prepared statements)** so user input is never concatenated into SQL.
- Validate the `category` parameter against an **allowlist** of known categories.
- Return generic error messages to users (avoid leaking SQL errors).

6. Lessons Learned
1. User input should never be trusted without validation.
2. Unsafe SQL queries can expose sensitive database information.
3. Burp Suite is useful for identifying and testing vulnerable parameters.
4. Boolean logic can be used to manipulate SQL query conditions.
5. Parameterized queries are essential for preventing SQL Injection.
6. Security testing should include both exploitation and verification of fixes.

