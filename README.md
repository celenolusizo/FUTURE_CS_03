# FUTURE_CS_03
API Security risk analysis
# Author
Nolusizo Cele
+27 613974917
celenolusizo@gmail.com

CYBERSECURITY ASSESSMENT: API SECURITY TESTING
Task 3 
Date: 29 April 2026

# EXECUTIVE SUMMARY
Black-box security assessment of public REST API jsonplaceholder.typicode.com 
identified 3 Medium-risk vulnerabilities aligned with OWASP API Top 10 2023. 
Primary issues: unauthenticated access to PII, broken object level authorization, 
and lack of input validation. Combined POPIA compliance exposure estimated at 
R120,000+. API demonstrates development-level security controls unsuitable for 
production deployment with customer data.

# METHODOLOGY & SCOPE
Tool: Insomnia v9.x for Windows
Target: https://jsonplaceholder.typicode.com — public demonstration API
Testing Type: Read-only, black-box, unauthenticated
Standard: OWASP API Security Top 10 2023
Scope Limitation: No data modification performed. No brute force or denial of service testing.
Date Tested: 29 April 2026

# DETAILED FINDINGS

Finding 3.1: Unauthenticated Endpoint with Excessive Data Exposure MEDIUM — OWASP API2:2023 & API3:2023
Description: GET /users/1 endpoint returns HTTP 200 OK without Authorization header.
Test Method: GET https://jsonplaceholder.typicode.com/users/1 with no authentication
Result: Response body disclosed PII including email: Sincere@april.biz, phone number, 
full physical address, and website details.
Business Impact: Violates POPIA Section 19 data minimization principle. Public email 
exposure enables targeted spear-phishing campaigns. Estimated breach notification 
cost: R50 per record. For 10,000 users = R500,000 exposure.
Evidence: Appendix A, Figure 1
Remediation: Implement API key or OAuth 2.0 authentication. Return 401 Unauthorized 
for anonymous requests. Create public user DTO excluding email, phone, and address.
Timeline: Critical — 1 sprint

Finding 3.2: Broken Object Level Authorization — MEDIUM — OWASP API1:2023
Description: Sequential access to user resources without authorization checks.
Test Method: Unauthenticated GET requests to /users/1, /users/2, /users/3
Result: All returned 200 OK with different users' PII. /users/2 disclosed 
Shanna@melissa.tv. /users/3 disclosed Nathan@yesenia.net.
Business Impact: Horizontal privilege escalation via Insecure Direct Object Reference. 
Attacker can enumerate entire user database by incrementing ID parameter. Enables 
bulk data harvesting for fraud.
Evidence: Appendix A, Figure 2
Remediation: Implement object-level authorization middleware. Verify JWT subject 
claim matches requested resource owner ID or user has administrative role before 
returning data.
Timeline: High priority — 2 sprints

Finding 3.3: Lack of Input Validation — MEDIUM — OWASP API8:2023
Description: API accepts malformed input without server-side validation.
Test Method: POST /posts with payload {"title":"","userId":"not-a-number"}
Result: 201 Created returned. API accepted empty required field 'title' and 
non-integer 'userId' value. Response echoed invalid data with generated id: 101.
Business Impact: Database pollution with invalid records. Type confusion may cause 
downstream application crashes when userId processed as integer. Empty titles create 
potential for stored XSS if rendered unsanitized in web interfaces.
Evidence: Appendix A, Figure 3
Remediation: Implement JSON schema validation at API gateway. Enforce constraints: 
title minimum 3 characters, userId must be integer. Return 400 Bad Request with 
detailed validation errors for non-compliant payloads.
Timeline: Medium priority — 1 sprint

# POSITIVE SECURITY CONTROLS OBSERVED
.1 HTTPS Enforced: All endpoints redirect HTTP to HTTPS using TLS 1.3. Mitigates 
network eavesdropping risk.
.2 CORS Policy: Access-Control-Allow-Origin header not set to wildcard, reducing 
cross-site request forgery attack surface.

#  RISK SUMMARY
Risk Level | Count | Remediation Timeline
Medium     | 3     | Remediate within 30 days
Total Findings: 3

# CONCLUSION
The tested API exhibits multiple OWASP API Top 10 vulnerabilities characteristic of 
development and mocking environments. Current implementation is unsuitable for 
processing real customer data under POPIA regulatory requirements. Production 
deployment requires: 1) Authentication and authorization controls, 2) Input schema 
validation, 3) Security header implementation. Recommend comprehensive security 
architecture review prior to go-live.

#  REFERENCES
OWASP Foundation. (2023). OWASP API Security Top 10 2023. https://owasp.org/API-Security

# APPENDICES
Appendix A: Evidence Screenshots
Figure 1: GET /users/1 returning 200 OK with PII disclosure including email field
Figure 2: BOLA demonstration — different emails returned for /users/1, /users/2, /users/3
Figure 3: POST /posts accepting invalid payload with 201 Created response
