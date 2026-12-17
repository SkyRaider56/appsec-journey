# appsec-journey

My path from SDET to Application Security, written as engineering notes rather than lab dumps.

Every topic follows one format:

| Step | Question it answers |
| --- | --- |
| **Vuln** | What is the bug class, and why does it happen? |
| **Test** | How do I prove it with a deterministic, repeatable test? |
| **Rule** | Which static rule (Semgrep) or CI check catches it earlier? |
| **Fix** | What is the correct fix, and how does the test confirm it? |

> Lab solutions and copy-paste payloads are intentionally left out. The focus is on understanding and on turning findings into regression tests.

## Topics

| # | Topic | Source | Status |
| --- | --- | --- | --- |
| 01 | SQL injection | PortSwigger Academy | ⏳ |
| 02 | Access control / IDOR | PortSwigger Academy | ⏳ |
| 03 | Authentication | PortSwigger Academy | ⏳ |
| 04 | XSS | PortSwigger Academy | ⏳ |
| 05 | SSRF | PortSwigger Academy | ⏳ |
| 06 | JWT attacks | PortSwigger Academy | ⏳ |

## Layout

```
topics/
  01-sqli/
    README.md      # vuln → test → rule → fix
    test_*.py      # regression test against a local lab
    rule.yaml      # Semgrep rule, when applicable
```

## Goal

Burp Suite Certified Practitioner (BSCP), mid-2027.
