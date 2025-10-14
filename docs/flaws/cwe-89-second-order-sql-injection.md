CWE-89: Improper Neutralization of Special Elements used in an SQL Command ('SQL Injection') in VeraDemo
========================================================================================================

Second Order SQL Injection occurs when data is stored in a way that does not immediately cause issues, but can lead to problems later when used in a query.

When certain actions are performed, VeraDemo may create descriptions that include user data. If this data is not properly handled, it can lead to security vulnerabilities.

Mitigate
--------
Use a whitelist to ensure data (like a username) only contains alphanumeric characters.

Remediate
---------
Query the data using prepared statements.

Resources
---------
* [CWE 89](https://cwe.mitre.org/data/definitions/89.html)
* [Wikipedia: SQL injection: Second order SQL injection](https://en.wikipedia.org/wiki/SQL_injection#Second_order_SQL_injection)
