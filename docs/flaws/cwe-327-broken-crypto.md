CWE-327: Use of a Broken or Risky Cryptographic Algorithm in VeraDemo
========================================================================================================

VeraDemo uses a known weak hashing function for user passwords. This can lead to security vulnerabilities.

Mitigate
--------
Use stronger hashing methods with added security measures.

Remediate
---------
Implement a robust hashing algorithm for password storage.
