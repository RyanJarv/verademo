CWE-501: Trust Boundary Violation in VeraDemo
=============================================

VeraDemo identifies a logged-in user by the username stored in the session. This can lead to potential issues if the registration process is not completed properly.

Mitigate
--------
Rename the session variable to avoid confusion.

Remediate
---------
Create a new session upon user login.
