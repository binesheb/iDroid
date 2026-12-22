# Fork implementation roadmap

Scope: maintain the iDroid fork while preserving upstream architecture, attribution, DCO and clean-room rules. This is a fork governance plan, not an upstream commitment. See [architecture](architecture.md), [building](building.md), [development](development.md), [known issues](../KNOWN-ISSUES.md) and [contributing](../CONTRIBUTING.md).

## Requirements and milestones
| ID | Requirement / task | Dependency | Status | Acceptance |
|---|---|---|---|---|
| IDR-T01 | Establish supported device and guest compatibility matrix | Upstream requirements | PLANNED | Map each supported configuration to a reproducible boot and regression test |
| IDR-T02 | Review guest/host isolation and native parsers | Threat model | PLANNED | Document trust boundaries; negative tests for unauthorized host access and malformed inputs |
| IDR-T03 | Verify firmware provenance and import integrity | Vendor authenticity mechanism | PLANNED | Document trust chain and reject corrupted or unauthenticated inputs where authenticity is supported |
| IDR-T04 | Reproducible build and release integrity | Toolchain and signing policy | PLANNED | Clean build, tests, SBOM, license review, verified signature and provenance |
| IDR-T05 | Operational documentation and rollback | Device matrix | PLANNED | Document backup, recovery, diagnostics and rollback; exercise on supported hardware |

Owners unassigned pending confirmation. Architecture decisions: preserve upstream architecture; document fork-specific deviations as ADRs before implementation. Lifecycle: requirements, threat model, implementation, regression, release, maintenance and retirement. No production or hardware readiness claim.

## Security and privacy
NIST SSDF SP 800-218 (PO.1, PW.1, PW.4, PW.7, PW.8, PS.2, RV.1); mobile controls adapted from OWASP MASVS, native memory safety and platform guidance; CWE for confirmed weaknesses; SLSA/OpenSSF for provenance and CI. ASVS only for applicable web services. Assess guest filesystem sharing, permissions, native parsers, firmware authenticity, logging and personal data retention. Architecture describes ZIP CRC checking, which alone does not prove authenticity; other integrity controls require source review. These are assessment targets, not confirmed vulnerabilities.

## Canonical findings tracker
No new source-level vulnerability established by the 2026-12-22 documentation review. For each confirmed issue record stable ID, severity, confidence, exact evidence, impact/assets, remediation, linked task, known owner, dependencies, status, acceptance, verification evidence, reviewer/date and residual risk. Approved statuses: NOT ASSESSED, OPEN, PLANNED, IN PROGRESS, BLOCKED, FIXED—UNVERIFIED, VERIFIED, ACCEPTED RISK. Recheck before closure; commits alone do not establish verification.

## Release gates and operations
Require clean documented build, relevant unit/integration and ABI tests, native static analysis, dependency and secret scans, license review, SBOM, least-privilege CI, signed/provenanced artifacts where feasible, review controls, device smoke tests and documented rollback. Record exceptions with risk and approval. Do not distribute vendor firmware without authorization. Diagnostics must avoid secrets and personal data; document recovery of app-private guest data and test restore where applicable. Deployment follows building.md; rollback uses a verified compatible prior artifact and documented data compatibility. All gates NOT ASSESSED until evidence recorded. Review date 2026-12-22: documentation inventory only; no build or device test performed.
