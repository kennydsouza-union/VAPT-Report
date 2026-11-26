# Mediroza Hospital — Web App Pentest Writeup


**Type:** Black-box, unauthenticated web application test (lab/training environment)

**Overall Risk:** 🔴 Critical

**Tools:** Browser-based recon, `wget`, manual SQL injection testing


## TL;DR

A disclosed `robots.txt` entry led to an exposed directory listing, which exposed a database backup containing staff PII — and separately, the patient portal login was vulnerable to a classic SQL injection auth bypass that exposed patient PHI with zero valid credentials.

## Findings

| # | Finding | Severity | Impact |
|---|---------|----------|--------|
| 1 | Information disclosure via `robots.txt` | Low | Recon aid |
| 2 | Directory listing exposes DB backup | Critical | Staff PII + salary data |
| 3 | Directory listing on `/patient/` + exposed error log | Medium | App internals disclosed |
| 4 | SQL injection — login auth bypass | Critical | Full account takeover |
| 5 | Unauthorized access to patient lab reports | Critical | Patient PHI exposure |

## Attack Chain

```
robots.txt discloses /old/, /staff/, /patient/
        ↓
/old/ returns directory listing → mediroza_db_backup_2019.sql
        ↓
DB dump contains staff table: full_name, national_id, salary, etc.
        ↓
/patient/login.php vulnerable to SQLi: username = admin' --
        ↓
Authenticates with no password check (comment truncates query)
        ↓
Lands on portal.php → lists real patient names + lab reference numbers
```

## Root Causes

- Reliance on `robots.txt` as a pseudo-access-control mechanism
- Directory indexing (`Options +Indexes`) left enabled in production
- Legacy backups never purged from the web root
- Raw string concatenation building SQL queries (no parameterization)

## Remediations

1. Remove sensitive paths from `robots.txt`; enforce access control server-side instead
2. Disable directory listing (`Options -Indexes` / LiteSpeed equivalent)
3. Purge stale backups and legacy files from production web roots
4. Replace string-concatenated SQL with parameterized queries / prepared statements
5. Rotate credentials and audit access logs for prior exploitation of the auth bypass

---

Kenny D'souza 

LinkedIn - https://www.linkedin.com/in/kenny-d-souza-/
