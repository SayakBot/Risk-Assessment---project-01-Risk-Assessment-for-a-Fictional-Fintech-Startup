# 🧪 Practical Exercise — Risk Assessment for a Fictional Fintech Startup

> **Scenario:** *PaySwift* is a fictional early-stage fintech startup that lets users send money, pay bills, and manage a digital wallet via a mobile app. They have 12 employees, a cloud-hosted backend on AWS, and are handling real user financial data from day one.

---

### Step 1 — Identify Assets and Data

The first thing I'd do is sit down with the founding team and map out everything worth protecting. For PaySwift, that list looks like:

- **Customer PII** — names, phone numbers, email addresses, KYC documents
- **Financial transaction data** — payment history, wallet balances
- **Banking API credentials** — keys connecting PaySwift to payment rails
- **Mobile app source code** — the product itself
- **AWS infrastructure** — servers, databases, storage buckets
- **Employee devices** — laptops used by developers and ops

---

### Step 2 — Identify Threats

Next, I'd think about *who or what* could harm these assets. For a fintech startup, the realistic threat landscape includes:

- External attackers targeting financial data or credentials
- Phishing attacks on employees (especially developers with production access)
- Third-party API/vendor compromise (payment processors, KYC providers)
- Accidental data exposure — misconfigured S3 buckets, public repos
- Insider threats — a disgruntled early employee with broad access
- Regulatory non-compliance leading to forced shutdown (RBI, PCI-DSS, etc.)

---

### Step 3 — Identify Vulnerabilities

Then I'd look at the weaknesses that make those threats dangerous for PaySwift specifically:

- No dedicated security team at this stage — devs wear every hat
- Broad IAM permissions on AWS — easy to misconfigure
- API keys potentially hardcoded in the codebase (common startup sin)
- No formal offboarding process — ex-employees may retain access
- Logging and monitoring not yet set up properly
- No penetration testing done before launch

---

### Step 4 & 5 — Likelihood and Impact

For each risk, I'd score it on a simple 1–5 scale for both likelihood and impact.

| Risk | Likelihood (1–5) | Impact (1–5) |
|------|-----------------|--------------|
| Misconfigured cloud storage exposing user data | 4 | 5 |
| API key leaked via public GitHub repo | 3 | 5 |
| Phishing attack on developer | 3 | 4 |
| Regulatory fine for non-compliance | 2 | 5 |
| Insider data theft | 2 | 4 |

---

### Step 6 — Risk Score

Risk Score = Likelihood × Impact. The top risks for PaySwift:

| Risk | Score | Priority |
|------|-------|----------|
| Misconfigured cloud storage | 20 | 🔴 Critical |
| API key leak via GitHub | 15 | 🔴 Critical |
| Phishing on developer | 12 | 🟠 High |
| Regulatory non-compliance | 10 | 🟠 High |
| Insider threat | 8 | 🟡 Medium |

---

### Step 7 — Compare with Risk Appetite

For an early-stage startup handling real money, I'd set the risk appetite threshold at **8**. Anything above that needs action before launch. PaySwift has **4 risks above appetite** — all requiring treatment.

---

### Step 8 — Risk Treatment

| Risk | Treatment | Action |
|------|-----------|--------|
| Misconfigured cloud storage | **Mitigate** | Enable AWS Config rules, block public S3 access by default |
| API key leak | **Mitigate** | Secret scanning in CI/CD pipeline (e.g., GitGuardian), rotate all keys |
| Phishing on developer | **Mitigate** | MFA on all accounts, security awareness training |
| Regulatory non-compliance | **Mitigate** | Engage a compliance consultant, map to PCI-DSS and local regulations |
| Insider threat | **Accept + Monitor** | Role-based access controls, audit logs, formal offboarding checklist |

---

### Step 9 — Document

All findings go into a **Risk Register** — a living document that records each risk, its score, the owner responsible, the treatment chosen, and the current status. For PaySwift, this would be maintained in a shared internal doc (or tool like Notion/Jira), reviewed every sprint.

---

### Step 10 — Monitor

Risk doesn't freeze after the assessment. For PaySwift, I'd set up:

- **Monthly reviews** of the risk register for the first year
- **Automated alerts** for cloud misconfigurations (AWS Security Hub)
- **Quarterly access reviews** — who has access to what, and do they still need it?
- **Re-assessment triggers** — any new feature, integration, or team change kicks off a scoped re-assessment

---

### 💡 One-Line Summary

A fintech startup handling real money has zero room for "we'll fix it later" — a structured risk assessment done early catches the critical gaps before they become headlines.

---

## 🔗 Connect

If you're working in GRC, compliance, or security risk — happy to connect and share notes!
