CWE-502: Deserialization of Untrusted Data in VeraDemo
======================================================

VeraDemo implements its own method for user authentication. This can be found in the ```com.veracode.verademo.controller.UserController``` class. The class has a method that handles user login and updates a cookie with user information.

The application retrieves the current user by fetching the cookie value. This approach relies on the browser to supply serialized data, which can lead to potential security risks if not handled properly.

Mitigate
--------
Implement measures to validate and secure the serialized data before use.

Remediate
---------
Avoid providing serialized data to untrusted parties and consider using safer serialization methods.

Resources
---------
* [CWE-502](https://cwe.mitre.org/data/definitions/502.html)
