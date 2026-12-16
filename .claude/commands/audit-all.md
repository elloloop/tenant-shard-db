# Full Compliance Audit — Optional Manual Audit

**Optional — run ONLY when explicitly requested via `/audit-all`. Do NOT run automatically.** Perform a single unified compliance review unless the user explicitly asks to spawn specialist subagents.

## Process

1. Create the `audit-reports/` directory if it doesn't exist

2. Audit each area (`/audit-soc2`, `/audit-gdpr`, `/audit-hipaa`, `/audit-iso27001`, `/audit-ccpa`) in a single pass (or spawn specialist auditors only if requested):

3. After all audits complete, create a MASTER REPORT:

   `audit-reports/compliance-summary-{date}.md`

   Include:
   
   ### Executive Summary
   Overall compliance posture. Red/amber/green per certification.
   
   ### Readiness Dashboard
   ```
   Certification    Ready?   Score    Blockers
   SOC 2 Type I     ___      ___%     ___
   SOC 2 Type II    ___      ___%     ___
   ISO 27001        ___      ___%     ___
   GDPR             ___      ___%     ___
   CCPA             ___      ___%     ___
   HIPAA            ___      ___%     ___
   ```
   
   ### Cross-Certification Gaps
   Findings that affect MULTIPLE certifications (fix once, pass many).
   Prioritize these — highest ROI.
   
   ### Priority Remediation Plan
   Ordered by: (number of certifications affected × severity)
   1. ___
   2. ___
   3. ___
   ...
   
   ### Timeline to Certification
   Estimated weeks to each certification assuming remediation starts now.

4. Create GitHub issues for the top 10 remediation items, labeled "compliance".

## Schedule
This audit should be run:
- Monthly during development (track progress)
- Quarterly after initial certification (maintain compliance)
- After any major architecture change
- Before any certification audit engagement
