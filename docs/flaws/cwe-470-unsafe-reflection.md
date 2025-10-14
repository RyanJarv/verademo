CWE-470: Use of Externally-Controlled Input to Select Classes or Code ('Unsafe Reflection') in VeraDemo
=======================================================================================================

The application allows users to specify commands for certain actions. This can lead to potential misuse if not properly validated.

Mitigate
--------
Implement a list of allowed commands.

Remediate
---------
Use a whitelist for command values in the application.
