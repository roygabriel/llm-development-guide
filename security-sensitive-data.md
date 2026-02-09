# Security & Sensitive Data

Using LLMs in a professional environment requires careful attention to what data you share and how you share it. This page covers security practices, data handling, and compliance considerations.

---

## The Core Principle

**Assume anything you send to an LLM could be logged, stored, or used for training.**

Even with enterprise agreements and data protection promises, treat LLM interactions with the same caution you'd apply to any external service.

---

## What NEVER to Share with LLMs

### Absolute No-Go List

| Category | Examples | Why |
| --- | --- | --- |
| **Credentials** | API keys, passwords, tokens, certificates | Direct security breach if exposed |
| **PII** | SSNs, full names + addresses, health records | Legal liability, privacy violations |
| **Customer Data** | Real customer records, emails, transactions | Privacy laws, contractual obligations |
| **Proprietary Secrets** | Trade secrets, unreleased product details | Competitive harm, IP loss |
| **Security Configs** | Firewall rules, security group details, IAM policies | Attack surface exposure |
| **Production Credentials** | Database connection strings, service accounts | Direct production access |

### The "Would I Post This Publicly?" Test

Before pasting anything into an LLM:

> If this appeared on a public GitHub repo, would it be a problem?
> 

If yes, don't paste it.

---

## Safe Practices by Data Type

### Code

**Safe to share:**

- Open source code
- Generic patterns and algorithms
- Code with credentials/secrets removed
- Public API usage examples
- Code from public documentation

**Sanitize before sharing:**

- Internal code (remove company-specific details if needed)
- Configuration files (replace real values with placeholders)
- Database schemas (use generic names if sensitive)

**Never share:**

- Code containing hardcoded credentials
- Security-critical implementations (auth, crypto)
- Code that reveals security vulnerabilities

**Sanitization example:**

```go
// BEFORE (don't share)
db, err := sql.Open("postgres", 
    "host=prod-db.internal user=admin password=SuperSecret123 dbname=customers")

// AFTER (safe to share)
db, err := sql.Open("postgres", 
    "host=DATABASE_HOST user=DATABASE_USER password=DATABASE_PASSWORD dbname=DATABASE_NAME")
```

---

### Configuration Files

**Safe pattern:** Replace real values with descriptive placeholders

```yaml
# BEFORE (don't share)
apiVersion: v1
kind: Secret
metadata:
  name: api-credentials
data:
  api-key: YWN0dWFsLWFwaS1rZXktaGVyZQ==
  webhook-secret: cmVhbC13ZWJob29rLXNlY3JldA==

# AFTER (safe to share)
apiVersion: v1
kind: Secret
metadata:
  name: api-credentials
data:
  api-key: <BASE64_ENCODED_API_KEY>
  webhook-secret: <BASE64_ENCODED_WEBHOOK_SECRET>
```

---

### Error Messages and Logs

**Watch out for:** Logs often contain sensitive data accidentally

**Common leaks in logs:**

- Full request URLs with API keys
- User email addresses
- Session tokens
- Database connection strings
- Internal hostnames and IPs

**Before sharing logs:**

1. Search for common patterns: `key=`, `token=`, `password=`, `@` (emails)
2. Redact or replace sensitive values
3. Use generic identifiers: `user_123` instead of [`john.smith@company.com`](mailto:john.smith@company.com)

---

### Database Content

**Never share:**

- Actual production data
- Real customer records
- PII from any environment

**Safe to share:**

- Schema definitions (with generic column names if needed)
- Synthetic/fake test data
- Aggregated statistics without individual records
- Query patterns without real values

**Example:**

```sql
-- Don't share actual queries with real data
SELECT * FROM users WHERE email = 'john.smith@company.com';

-- Share the pattern
SELECT * FROM users WHERE email = '[USER_EMAIL]';
```

---

## Enterprise vs Consumer LLM Services

### Understanding the Difference

| Aspect | Consumer (Free/Personal) | Enterprise |
| --- | --- | --- |
| Data retention | Often stored, may train models | Typically no training, limited retention |
| Data location | May be anywhere | Often region-specific |
| Compliance | Minimal | SOC2, HIPAA BAA, etc. available |
| Access controls | Individual account | SSO, audit logs, admin controls |
| SLAs | None | Uptime and support guarantees |

### Use Enterprise Services When:

- Working with any internal code or systems
- Discussing proprietary architectures
- Including any potentially sensitive context
- Required by company policy

### Consumer Services Are OK For:

- Learning and experimentation with public information
- Generic coding questions with no company context
- Personal projects
- Working with open source code

---

## Approved Tools and Services

### Check Your Company Policy

Before using any LLM tool, verify:

1. **Is it on the approved list?** Most companies maintain a list of sanctioned tools
2. **Which tier/plan is approved?** Often enterprise plans only
3. **What are the usage restrictions?** Some tools approved for some purposes only
4. **Who do you contact for access?** IT, Security, or manager approval

### Common Enterprise Options

- **Claude for Enterprise** (Anthropic) - No training on inputs, SOC2
- **ChatGPT Enterprise** (OpenAI) - No training on inputs, SOC2
- **Azure OpenAI** - Microsoft enterprise controls, data stays in your tenant
- **Amazon Bedrock** - AWS enterprise controls, VPC options
- **Google Vertex AI** - GCP enterprise controls
- **Self-hosted models** - Full control, no external data sharing

### Browser Extensions and IDE Plugins

**Be cautious with:**

- Browser extensions that send page content to external services
- IDE plugins that share code context
- Tools that auto-complete using cloud services

**Verify:**

- What data does the tool send externally?
- Is there an enterprise/offline mode?
- Is it on your company's approved list?

---

## Prompt Sanitization Checklist

Before sending any prompt, review for:

- [ ]  **API keys or tokens** - Even partial keys can be dangerous
- [ ]  **Passwords or secrets** - Including environment variables
- [ ]  **Internal hostnames** - [`prod-db.internal.company.com`](http://prod-db.internal.company.com)
- [ ]  **IP addresses** - Internal network ranges
- [ ]  **Email addresses** - Especially customer emails
- [ ]  **Personal names** - When combined with other context
- [ ]  **Company-specific terms** - That reveal strategy or unreleased work
- [ ]  **File paths** - That reveal infrastructure details
- [ ]  **Database contents** - Any real records
- [ ]  **Credentials in URLs** - [`https://user:pass@host`](https://user:pass@host)

---

## Creating Sanitized Examples

### Template for Sanitization

When you need to share code but it contains sensitive elements:

1. **Copy the code**
2. **Create a sanitized version:**
    - Replace credentials with `<CREDENTIAL_TYPE>`
    - Replace internal hostnames with [`internal-service.example.com`](http://internal-service.example.com)
    - Replace real IPs with RFC 5737 documentation IPs (`192.0.2.x`, `198.51.100.x`, `203.0.113.x`)
    - Replace emails with [`user@example.com`](mailto:user@example.com)
    - Replace company names with generic terms
3. **Verify the sanitized version** still demonstrates the problem
4. **Share the sanitized version**

### Sanitization Script

Consider creating a sanitization script for common patterns:

```bash
#!/bin/bash
# sanitize.sh - Remove common sensitive patterns

sed -E '
  s/password[=:][^]*/password=REDACTED/gi
  s/api[_-]?key[=:][^]*/api_key=REDACTED/gi
  s/token[=:][^]*/token=REDACTED/gi
  s/[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}/user@example.com/g
  s/([0-9]{1,3}\.){3}[0-9]{1,3}/192.0.2.1/g
' "$1"
```

---

## Incident Response

### If You Accidentally Share Sensitive Data

**Immediate actions:**

1. **Stop** - Don't continue the conversation
2. **Screenshot** - Document what was shared (for incident report)
3. **Rotate credentials** - If any credentials were shared, rotate immediately
4. **Report** - Notify your security team per company policy
5. **Document** - Note what was shared, when, and to which service

**Don't panic, but don't delay.** The faster credentials are rotated, the lower the risk.

### Post-Incident

- Review how it happened
- Update your sanitization checklist
- Share learnings with team (without blame)
- Consider tooling to prevent recurrence

---

## Compliance Considerations

### Common Frameworks

| Framework | Key Concern | LLM Implication |
| --- | --- | --- |
| **GDPR** | Personal data of EU residents | No PII to non-compliant services |
| **HIPAA** | Protected health information | No PHI without BAA in place |
| **SOC2** | Security controls | Use SOC2-certified services |
| **PCI-DSS** | Payment card data | No card data to external services |
| **CCPA** | California consumer data | Similar to GDPR requirements |

### When in Doubt

If you're unsure whether something can be shared:

1. **Don't share it** - Err on the side of caution
2. **Ask** - Security team, legal, or your manager
3. **Sanitize** - Remove anything potentially sensitive
4. **Document** - Your decision and reasoning

---

## Quick Reference Card

| Data Type | Action |
| --- | --- |
| API keys, passwords, tokens | **NEVER** share |
| Customer PII | **NEVER** share |
| Production database contents | **NEVER** share |
| Internal code (sanitized) | OK with enterprise service |
| Architecture discussions | OK with enterprise service |
| Generic coding questions | OK with any service |
| Open source code | OK with any service |
| Error messages | **SANITIZE** first |
| Configuration files | **SANITIZE** first |
| Log files | **SANITIZE** first |
