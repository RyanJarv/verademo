CWE-89: Improper Neutralization of Special Elements used in an SQL Command ('SQL Injection') in VeraDemo
========================================================================================================

VeraDemo uses untrusted data in the construction of SQL queries.
This can lead to potential security issues if not handled properly.

Mitigate
--------
Use a whitelist to ensure data (like a username) only contains alphanumeric characters.

Remediate
---------
Query the data using prepared statements.

Resources
---------
* [CWE 89](https://cwe.mitre.org/data/definitions/89.html)
* [Wikipedia: SQL injection](https://en.wikipedia.org/wiki/SQL_injection)
