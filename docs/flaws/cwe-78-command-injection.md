CWE-78: Improper Neutralization of Special Elements used in an OS Command ('OS Command Injection') in VeraDemo
==============================================================================================================

VeraDemo has a page called **Tools**, available at `/verademo/tools`.

This page allows users to perform certain actions that involve executing commands without proper validation.

Mitigate
--------
Validate input to ensure it meets expected criteria.

Remediate
---------
Implement validation for inputs and use a whitelist for allowed command options.

Resources
---------
* [CWE 78](https://cwe.mitre.org/data/definitions/78.html)
* https://downloads.veracode.com/securityscan/cwe/v4/java/78.html#example
