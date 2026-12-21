OWASP Juice Shop – Web Application Security Assessment

Project Overview

A practical Web Application Vulnerability Assessment and Penetration Testing (VAPT) project conducted against OWASP Juice Shop in a local lab environment using Kali Linux, Docker, and Burp Suite Community Edition.

Objectives

- Practice web application reconnaissance.
- Test authentication and SQL injection.
- Explore Cross-Site Scripting (XSS).
- Inspect APIs, access control, and HTTP security headers.
- Document testing activities and evidence.

Tools & Technologies

- Kali Linux
- Docker
- OWASP Juice Shop
- Burp Suite Community Edition
- Burp Repeater
- Burp Browser

Testing Activities

- Application reconnaissance and HTTP request analysis.
- Authentication and SQL injection challenge testing.
- DOM-based XSS challenge testing.
- Product search API inspection.
- Access-control testing.
- Security header inspection.
- Error-handling analysis.

Key Observations

- Successfully completed selected SQL injection challenges for Admin, Jim, and Bender.
- Successfully completed a DOM-based XSS challenge.
- A crafted product-search input returned an HTTP 500 response containing SQLite error information.
- An unauthenticated admin configuration endpoint returned HTTP 200, but no sensitive information was confirmed.
- Several HTTP security headers were observed; other headers were not present in the inspected responses.

Limitations

Database Schema challenge, session management, and comprehensive API and security-header testing were not completed.

Project Report

"View the VAPT Report" (https://github.com/muhammed-adil789/OWASP-Juice-Shop-VAPT/blob/main/OWASP%20Juice%20shop%20-%20VAPT%20Project%20Report.pdf)

Evidence

Fifteen screenshots documenting the testing activities are included in this repository.

Disclaimer

This project was conducted for educational purposes in a locally hosted OWASP Juice Shop lab. Testing was limited to the intentionally vulnerable application under my control. No real-world or third-party systems were targeted. The documented observations are not a claim of a complete security audit.
