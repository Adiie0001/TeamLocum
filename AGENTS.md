# 🤖 REPOSITORY AGENT GUIDE — `TeamLocum` (.NET 10 LTS MVC Healthcare Platform)

## 1. Architecture Overview
Production-grade ASP.NET Core 10 MVC locum staffing platform with ASP.NET Identity + role approvals, shift lifecycle state machine (`Open -> Filled -> Completed` / `Cancelled`), SQLite concurrency triggers (`booking_overlap`), transparent scoring (`RuleBasedShiftMatcher`) with optional anonymized `GeminiShiftMatcher`, and interactive Admin Zero-Model Schema Inspector (`/Admin/Schema`, `/api/schema/discovery`).

## 2. Core Engineering & Security Invariants
- **Service-Layer Authorization (`Actor` Pattern):** Authorization, approval gates, and ownership checks live inside services as well as controllers; unauthorized resource probing returns `404` rather than leaking existence.
- **Triple-Layer Overlap Prevention:** Overlapping doctor assignments are prevented at service validation, SQLite trigger level, and concurrency race tests.
- **Zero-PII AI Boundary:** Optional `GeminiShiftMatcher` transmits only opaque anonymized references (`c1`, `c2`...) and validates outputs strictly against sent candidates; never transmit clinician names, emails, or GMC numbers externally.
- **Security Headers & Anti-Forgery:** Strict CSP (no inline scripts/styles), global anti-forgery POST enforcement, HttpOnly cookies, and no secret leakage (`SECURITY.md`).
- **Human-Engineered Craftsmanship (Zero AI-Slop):** Produce intentional, top-percent senior-engineer code, UI, and documentation free of generic template clichés, padded fluff, or unverified claims.

## 3. Mandatory Verification Gates
Before committing or claiming completion, run:
```bash
dotnet build --configuration Release -warnaserror
dotnet test TeamLocum.Tests/TeamLocum.Tests.csproj --configuration Release
```
- Respect `.editorconfig` (`utf-8`, `lf`, file-scoped namespaces in `.cs`) and ensure EF Core model changes always include a clean migration.
