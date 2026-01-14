# Security Policy: Developer Responsibilities

This policy applies to all repositories within the f-org1 organization.

## 🛡️ Mandatory Fix Requirements
Developers are strictly responsible for maintaining the security posture of their applications.

**Before pushing to the default branch (main/master) or merging a Pull Request, you MUST:**
1. Fix all **CRITICAL** severity vulnerabilities.
2. Fix all **HIGH** severity vulnerabilities.

## 🚫 Enforcement
- Pull Requests containing unresolved Critical or High vulnerabilities will be blocked from merging.
- Security scans (CodeQL, Dependabot, and Secret Scanning) are mandatory.

## 🚩 Reporting Vulnerabilities
Do not report security vulnerabilities via public issues. Please email: 
**appsec@mouser.com**
