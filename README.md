# Securing-an-E-Commerce-Website-and-Online-Payment-System
A hands-on security hardening project using OWASP Juice Shop, a deliberately vulnerable e-commerce application. The project demonstrates how security controls can be implemented, tested, and validated through before-and-after assessments using OWASP ZAP.
**Lab Disclaimer**: All testing was performed on a self-hosted Juice Shop instance in an isolated lab environment using test accounts and test payment data only.

**Project Overview**

**Objective**: Secure an e-commerce platform against common web application threats such as SQL injection, XSS, account compromise, phishing, and unauthorized access.

**Technologies**: OWASP Juice Shop, Nginx, ModSecurity, OWASP CRS, Wazuh, OWASP ZAP, Postfix, BIND9, OpenDKIM, Ubuntu Server, Kali Linux.

**Security Controls Implemented**\
Web & Application Security\
Enforced HTTPS with TLS 1.2/1.3.\
Added security headers (HSTS, CSP, X-Frame-Options, etc.).\
Implemented ModSecurity WAF with OWASP CRS.\
Blocked SQL injection and XSS attempts.

**Payment Security**\
Replaced stored card numbers with payment tokens.\
Demonstrated PCI DSS data minimization principles.

**Identity & Access Management**\
Implemented TOTP-based Multi-Factor Authentication (MFA).\
Fixed role-based access control (RBAC) weaknesses.\
Prevented privilege escalation through mass-assignment vulnerabilities.

**Email & Phishing Protection**\
Configured SPF, DKIM, and DMARC\
Created a phishing awareness guide for users.

**Monitoring & Detection**\
Integrated Wazuh monitoring and file integrity monitoring.\
Created custom detection rules for:\
Failed logins\
Brute-force attacks\
Admin page probing\
Injection attempts

**Key Improvements**\
Eliminated high-risk SQL injection findings.\
Added missing security headers.\
Enforced HTTPS and modern TLS configurations.\
Reduced attack surface through WAF protections and RBAC fixes.

**Key Findings**\
Layered security controls provide stronger protection than any single control.\
Proper authorization enforcement is as important as secure role assignment.\
Independent security testing can uncover implementation gaps and regressions\.
Security monitoring should align with identified vulnerabilities for better detection coverage.

**Skills Demonstrated**\
Web Application Security\
OWASP Top 10 Mitigation\
Threat Modeling (STRIDE)\
Security Hardening\
WAF Configuration\
RBAC & MFA Implementation\
PCI DSS Security Concepts\
Security Monitoring (Wazuh)\
Vulnerability Assessment (OWASP ZAP)\
Incident Response Planning

**Author**: Suman
