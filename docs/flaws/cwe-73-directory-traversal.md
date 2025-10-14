CWE-73: External Control of File Name or Path in VeraDemo
========================================================================================================

VeraDemo uses user-supplied data to construct file paths. This can lead to potential security risks.

Mitigate
--------
Ensure that file paths are validated and sanitized.

Remediate
---------
Avoid using external data in file path construction.
