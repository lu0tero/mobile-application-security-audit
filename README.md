# Mobile Security Assessment – Android Application Audit

## Overview

This project involved a security assessment of **InsecureApp**, an Android application, as part of the Cybersecurity Master's Degree at IMF Smart Education.

The objective was to identify, analyze, and document security vulnerabilities through static and dynamic testing, covering application configuration, data protection, network communications, and runtime security mechanisms.

## Testing Environment

- **Auditor OS:** Kali Linux
- **Android Emulator:** Genymotion – Android 10.0
- **Backend Server:** Python – Port 8888

## Assessment Scope

The audit covered the following areas:

- **Static Analysis:** APK inspection and AndroidManifest.xml review.
- **Dynamic Analysis:** Network traffic analysis during application execution.
- **Security Mechanisms:** Evaluation and bypass testing of root and emulator detection.
- **Authentication:** Assessment of authentication controls and exported components.
- **Data Protection:** Review of encryption mechanisms, credential transmission, and local storage.

## Key Findings

The assessment identified **11 security vulnerabilities** across different areas of the application.

| ID | Vulnerability | Severity |
|---|---|---|
| VULN-01 | Application Running in Debug Mode | Medium |
| VULN-02 | Unprotected Exported Components | High |
| VULN-03 | Excessive Permission Privileges | Medium |
| VULN-04 | Hardcoded AES Encryption Key | High |
| VULN-05 | Static Initialization Vector (IV) | High |
| VULN-06 | Credentials Transmitted in Plaintext | Critical |
| VULN-07 | Filesystem Access Through Debugging | High |
| VULN-08 | Insecure Credential Storage | High |
| VULN-09 | Authentication Bypass Through Exported Component | Critical |
| VULN-10 | Root Detection Bypass | Medium |
| VULN-11 | Emulator Detection Bypass | Low |

### Vulnerability Distribution

- **Critical:** 2
- **High:** 5
- **Medium:** 3
- **Low:** 1

## Methodology

The assessment combined static inspection of the APK and its manifest with dynamic testing in an emulated Android environment. Network communications and runtime security mechanisms were also examined to identify weaknesses and assess their potential impact.

## Skills Demonstrated

- Android Application Security
- APK Static Analysis
- AndroidManifest.xml Analysis
- Dynamic Application Analysis
- Network Traffic Analysis
- Encryption and Data Protection Assessment
- Insecure Data Storage Identification
- Exported Component Security
- Authentication Bypass Testing
- Root and Emulator Detection Bypass

## Project Information

- **Type:** Academic Practical Project
- **Field:** Mobile Application Security
- **Application:** InsecureApp (Android)
- **Institution:** IMF Smart Education

## Report

📄 **[View Mobile Security Assessment Report (PDF)](Mobile%20Application%20Security%20Audit%20-%20Lucas%20Otero%20Spina.pdf)**

## Disclaimer

This assessment was conducted in a controlled academic environment against the provided application. All testing activities were limited to the authorized scope of the project.
