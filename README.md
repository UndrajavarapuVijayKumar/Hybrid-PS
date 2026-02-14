# Hybrid-PS
# Hybrid-PS Automation Framework

## 🚀 Project Overview
Hybrid Automation Framework using:

- Playwright (for authentication & session handling)
- Selenium WebDriver (for UI automation scenarios)
- Jenkins (CI/CD execution)
- Maven (Build management)

This framework handles SSO login using Playwright by capturing auth cookies and saving them locally. 
The cookies are then reused by Selenium tests to bypass login and execute UI test scenarios.

---

## 🏗 Architecture

1. Playwright:
   - Logs into application via SSO
   - Captures auth cookies
   - Saves them into `auth.json`

2. Selenium:
   - Reads cookies from `auth.json`
   - Injects cookies into browser session
   - Executes remaining test scenarios

3. Jenkins:
   - Runs Playwright step to refresh auth.json
   - Triggers Selenium test suite
   - Publishes reports

---



