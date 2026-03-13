# Web Application Security Testing using DVWA

This project demonstrates practical testing of common web application vulnerabilities using the Damn Vulnerable Web Application (DVWA) platform.

## Objective

The goal of this project is to understand how web application vulnerabilities work and how attackers exploit them. The project focuses on identifying security flaws and analyzing their impact based on OWASP Top 10 vulnerabilities.

## Tools Used

- Burp Suite
- Wireshark
- OWASP ZAP
- Kali Linux
- DVWA (Damn Vulnerable Web Application)

## Vulnerabilities Tested

### 1. SQL Injection
Tested login bypass using SQL payloads to retrieve unauthorized access to the database.

### 2. Cross-Site Scripting (XSS)
Injected malicious JavaScript code to demonstrate client-side script execution.

### 3. Command Injection
Tested improper input validation leading to execution of system commands.

### 4. Authentication Bypass
Analyzed weak authentication mechanisms and session handling.

## Methodology

1. Setup DVWA in a local testing environment.
2. Configure security level to low/medium for vulnerability testing.
3. Use Burp Suite to intercept and modify HTTP requests.
4. Identify vulnerabilities through manual testing and automated scanning.
5. Capture network packets using Wireshark to analyze attack behavior.

## Results

The testing successfully demonstrated how insecure coding practices can lead to serious vulnerabilities such as:

- Unauthorized database access
- Execution of malicious scripts
- Session hijacking
- Sensitive information disclosure

## Learning Outcomes

- Understanding OWASP Top 10 vulnerabilities
- Practical penetration testing experience
- HTTP request interception and manipulation
- Web security testing methodology

## Disclaimer

This project was performed in a controlled testing environment for educational and cybersecurity learning purposes only.
