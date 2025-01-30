**Requirements:**
      Cloudflare configuration for protecting the application. 

**Acceptance Criteria:**

Priority:
1. Website domain needs to be in cloudflare. ✅
2. Generate a SSL/TLS certificate to verify application domain. ✅

Optional:
1. Set up WAF. DDoS and Magic monitor rules to protect the application from common threats and safeguard against attacks. ✅ 

Notes:
* WAF (Web Application Firewall): WAF will protect my application from SQL injection and vulnerabilities by filtering and monitoring HTTP traffic.
* DDoS (Distributed Denial of Service): DDoS protection automatically detects attacks, ensuring the website remains online during large attacks.
* Magic Monitor (Health Checks): Magic Monitor monitors server's availability and performance.
