# Technical Support & Troubleshooting Runbooks

A compact collection of Tier 1–2 support checklists and triage templates I use to diagnose web, hosting, email, and API issues clearly in asynchronous ticket and chat environments.

## Included Guides
1. **[DNS, SSL & SMTP Email Deliverability Triage](#1-dns-ssl--smtp-email-deliverability-triage)**
2. **[Web App & REST API Bug Reproduction Template](#2-web-app--rest-api-bug-reproduction-template)**
3. **[Async Ticket Escalation Handoff Checklist](#3-async-ticket-escalation-handoff-checklist)**

---

## 1. DNS, SSL & SMTP Email Deliverability Triage
When a customer reports a down site, SSL warning, or undelivered transactional emails:
- **Check DNS propagation & records:** Verify `A`, `AAAA`, `CNAME`, and `MX` records match the active host (`nslookup` / `dig` / DNS checker). Watch for conflicting `A` + `CNAME` records on the root domain.
- **Verify SSL/TLS certificate chain:** Confirm the certificate covers both apex (`example.com`) and `www`, check expiration date, and test for mixed-content (`http://`) assets in Browser DevTools → Console/Security.
- **Inspect email authentication:** Confirm `SPF` (single `v=spf1` record, under 10 DNS lookups), `DKIM` selector alignment, and `DMARC` policy (`p=none/quarantine/reject`).
- **Isolate SMTP vs. inbox filtering:** Test SMTP auth/port (`587` STARTTLS / `465` SSL), check bounce codes (`550` auth/policy vs. `421`/`451` temp throttle), and review raw email headers (`Authentication-Results`).

---

## 2. Web App & REST API Bug Reproduction Template
Before escalating a customer bug to engineering, capture deterministic evidence in one pass:
- **Environment:** OS, browser + version, app/account ID (no secrets/PII), exact UTC timestamp.
- **Expected vs. Actual:** One sentence each, stating exact error text or HTTP status (`401`, `403`, `422`, `429`, `500`).
- **Minimal Repro Steps:** Numbered 1–5 steps verified in an incognito/clean session to rule out cached state or browser extensions.
- **Network & Console Evidence:** Failed endpoint URL, HTTP method, response status, request/correlation ID, and redacted console stack trace (strip `Authorization` headers, cookies, and API keys).

---

## 3. Async Ticket Escalation Handoff Checklist
- [ ] Summarized customer impact and urgency in the first two lines.
- [ ] Confirmed account/billing/permission state (active plan, MFA/SSO status, role scope).
- [ ] Listed what has **already been tested** so Tier 2/Engineering never repeats work.
- [ ] Attached sanitized logs, screenshots, or HAR excerpts with exact timestamps.
- [ ] Set a clear next-update expectation with the customer.
