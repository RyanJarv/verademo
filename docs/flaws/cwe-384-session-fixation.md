CWE-384: Session Fixation in VeraDemo
=====================================

The application uses session identifiers to manage user sessions. If not handled correctly, this can lead to vulnerabilities.

Mitigate
--------
Ensure that session identifiers are managed securely.

Remediate
---------
Change the session identifier after user login.
