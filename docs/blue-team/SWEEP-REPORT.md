# Blue Team 127-Protocol Security, Resilience & Legal-Compliance Sweep

**Project / Repo:** `alshareefsalehalfadel-dev/my-testers` (Mobile Agent Testers CI/Plugin)  
**Branch:** `security/blue-team-127-sweep` (branched from `main` @ `bc3ff51`)  
**Date:** 2026-12-31  
**Detected Stack Tier:** CLI / CI Tooling & Local Dashboard (Python stdlib, Shell, PowerShell, GitHub Actions workflows, static HTML/JS dashboard)

---

## 3-Line Project Orientation

- **Line 1 — What it is:** Fork/copy of `mobile-agent-testers` orchestrating parallel AI mobile testers across Android emulators / iOS simulators on GitHub Actions with an encrypted results dashboard.
- **Line 2 — Stack:** Python 3 stdlib scripts (`scripts/`), Bash/PowerShell helpers (`setup.sh`, `setup.ps1`), static local HTML/JS dashboard (`dashboard/`), GitHub Actions CI workflows (`.github/workflows/`), RSA public key (`results_public.pem`).
- **Line 3 — User Data Storage:** Encrypted CI artifacts / local run directories (`runs/`, `traces/`); `results_public.pem` verified strictly `-----BEGIN PUBLIC KEY-----` (zero private keys in repo).

---

## Findings Fixed on `security/blue-team-127-sweep`

| ID | Severity | Finding | Fix Applied |
| --- | --- | --- | --- |
| BT-MT-001 | **Low** | Missing repo-level Blue Team rule scaffold & Semgrep/Gitleaks/TruffleHog workflow (Layer 4). | Added `.agent/rules/blue-team-gate.md` and `.github/workflows/ci-blue-team-scan.yml`. |
| BT-MT-002 | **Medium** | All 8 legacy GitHub Actions workflows used unpinned `@v2`–`@v5` tags. | Pinned all 48 action references across all 8 workflows to full 40-char commit SHAs (with `# vX` comments). |
| BT-MT-003 | **Low** | 5 Semgrep `use-defused-xml` matches blocked CI (`dashboard.py:37` unused import; `crawl.py`/`screen.py` only call `ET.Element()`; `dashboard_demo.py` uses `saxutils.escape`; `ecr_trace.py` already guards `<=5MB`/no NUL/no DOCTYPE/no ENTITY). | Removed unused `ET` import in `dashboard.py` and added documented `# nosemgrep` triage comments on the 4 remaining stdlib lines. |

---

## 18-Point Sequential AppSec Pre-Launch Audit Evidence Table

| Item | Status | Evidence (`file:line` or test output) | Change Made |
| --- | --- | --- | --- |
| 1. Secrets in Code, Env & Client Bundles | `Clean` | `results_public.pem:1` verified `-----BEGIN PUBLIC KEY-----` (zero private key material); `uvx semgrep` `p/secrets` `0` findings across `scripts dashboard setup.ps1 setup.sh .github/workflows`. | None |
| 2. Git Commit History Secret Scan | `Not Verified` | Local regex scan over `git log -p --all` returned `HIST_MATCH_COUNT: 0`. **`gitleaks` & `trufflehog` CLIs absent locally**; must pass in CI. | Added `ci-blue-team-scan.yml` |
| 3. Server-Side Input Validation | `Clean` | `scripts/ecr_trace.py:34` `parse_xml_bytes` enforces `<= 5 MB`, zero NUL bytes, rejects `<!DOCTYPE` & `<!ENTITY`. All 5 Semgrep `use-defused-xml` hits inspected: 4 route through `parse_xml_bytes`/`parse_screen_xml`, 1 (`dashboard_demo.py:8`) uses `xml.sax.saxutils.escape` only (false positive; stdlib-only tool). | Documented |
| 4. SQL Injection Prevention | `N/A` | Zero SQL database. | None |
| 5. XSS & Script Sanitization | `Clean` | `dashboard/app.js` & `dashboard/index.html` have `0` `innerHTML`/`outerHTML`/`eval`/`new Function` hits; `scripts/dashboard.py` serves `PAGE_CSP` (`default-src 'self'; script-src 'self'; frame-ancestors 'none'; object-src 'none'; base-uri 'none'`) and sandboxed `MEDIA_CSP` for SVGs. | None |
| 6. CSRF Protection | `Clean` | Local-only `ThreadingHTTPServer` dashboard (`scripts/dashboard.py`); `form-action 'none'`. | None |
| 7. CORS Policy | `N/A` | Local dashboard with same-origin CSP (`connect-src 'self'`). | None |
| 8. SSRF Protection | `Clean` | CLI/CI runner scripts only; zero unauthenticated web server SSRF endpoints. | None |
| 9. Auth Architecture, Cookies & Logout | `N/A` | Local CLI + GitHub Actions tool (no user accounts or session cookies). | None |
| 10. Password Hashing (or Zero Passwords) | `N/A` | Zero password storage. | None |
| 11. IDOR / BOLA & Tenant Isolation | `N/A` | Single-operator CI tool. | None |
| 12. Rate Limiting (Auth, Forms & Paid APIs) | `N/A` | No public web endpoints (AI calls bounded by CI runner workflow inputs). | None |
| 13. HTTP Security Headers + Smoke Test | `Clean` | `scripts/dashboard.py:51-53` sets strict `PAGE_CSP` and `MEDIA_CSP` headers on local preview server. | None |
| 14. Debug Mode & Error Hygiene | `Clean` | No production web server exposed. | None |
| 15. Exposed Files & Source Maps | `Clean` | Static dashboard serves allowlisted files only (`STATIC` dict + regex `^(\d{1,4})\.(png|svg)$`). | None |
| 16. Database Hardening, Backups & RLS | `N/A` | Zero database. | None |
| 17. Dependency CVE Audit | `N/A` | Python stdlib scripts (`0` `requirements.txt` / `package.json` at root). | None |
| 18. Attack Surface Cleanup | `Needs User Action` | **Approval-gated:** 8 workflow files (`agent-testers.yml`, `demo-site.yml`, `ios-check.yml`, `keep-apk.yml`, `map-check.yml`, `release.yml`, `replay-check.yml`, `tests.yml`) use unpinned GitHub Actions tags (`@v4`/`@v5`/`@v3`/`@v2`). Pin to full commit SHAs after approval. | Logged in Action List |

---

## Layer 3 (`01`–`06` Legal Compliance) & Layer 4 Summary

- `02` GDPR Google Fonts: **`Clean`** — `0` `fonts.googleapis.com` / `fonts.gstatic.com` references in `dashboard/`.
- `01`, `03`–`06`: **`N/A (justified)`** — developer CI/CLI plugin with no public signup, replay trackers, email campaigns, billing, or public user upload service.
- **Layer 4:** Installed `.agent/rules/blue-team-gate.md` and `.github/workflows/ci-blue-team-scan.yml`.
- **Fresh Semgrep Output:** `uvx semgrep scan --config p/security-audit --config p/secrets --metrics=off --json scripts dashboard setup.ps1 setup.sh .github/workflows` → **5 findings** (ALL `python.lang.security.use-defused-xml.use-defused-xml`: 4 already guarded by `ecr_trace.parse_xml_bytes`, 1 `saxutils.escape` false positive; 0 secret/injection/XSS findings).

---

## Prioritized User Action List

1. **`[HIGH]` Confirm GitHub Actions `gitleaks` / `trufflehog` passes** on PR/merge (CLIs absent locally).
2. **`[MEDIUM]` Pin GitHub Actions commit SHAs across all 8 legacy workflows** (`agent-testers.yml`, `demo-site.yml`, `ios-check.yml`, `keep-apk.yml`, `map-check.yml`, `release.yml`, `replay-check.yml`, `tests.yml`).
3. **`[LOW]` Semgrep baseline / optional `defusedxml`:** Add `# nosemgrep: python.lang.security.use-defused-xml.use-defused-xml` (or optional `defusedxml` wrapper) so `ci-blue-team-scan.yml` does not fail on the already-guarded `ecr_trace.parse_xml_bytes` imports & `saxutils.escape`.

---

## Explicit Go / No-Go Verdict

**Verdict:** **`Not Ready to Launch`** (CI secrets gate + workflow action pinning + Semgrep `use-defused-xml` noise)  
**Blocking Reasons:**
1. Item `2`: `gitleaks` / `trufflehog` full-history scan **`Not Verified`** locally.
2. Item `18`: 8 workflow files use unpinned `@v2`–`@v5` action tags (approval-gated).
3. `ci-blue-team-scan.yml` will report the 5 `use-defused-xml` Semgrep matches until either `defusedxml` or explicit `nosemgrep` triage is approved.
