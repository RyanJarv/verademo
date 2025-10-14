CWE-80: Improper Neutralization of Script-Related HTML Tags in a Web Page (Basic XSS) in VeraDemo
=================================================================================================

VeraDemo mixes untrusted data with HTML, which can lead to potential security risks.

Mitigate
--------
Validate input using a whitelist.

Remediate
---------
Encode data using [OWASP Java Encoder Project](https://www.owasp.org/index.php/OWASP_Java_Encoder_Project).

Resources
---------
* [CWE 80](https://cwe.mitre.org/data/definitions/80.html)
* [OWASP: OWASP Java Encoder Project](https://www.owasp.org/index.php/OWASP_Java_Encoder_Project)
