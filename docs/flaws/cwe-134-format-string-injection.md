CWE-134: Use of Externally-Controlled Format String in VeraDemo
===============================================================

VeraDemo has a feature that provides hints for user passwords. However, the implementation may allow for unintended input manipulation.

Mitigate
--------
Apply input filtering to user inputs.

Remediate
---------
Use a different method for formatting user inputs.
