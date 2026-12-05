# Bug report template

Create one copy per observed issue. Use only synthetic data. Do not put Client A's identity or private contact information here.

| Field | Report |
|---|---|
| Bug ID | BUG-[NUMBER] |
| Summary | [SHORT DESCRIPTION] |
| Reported by | [TEAM MEMBER / ROLE] |
| Date observed | [DATE ACTUALLY OBSERVED] |
| App version / commit | [VERSION AND COMMIT] |
| Installer SHA-256 | [HASH OR NOT APPLICABLE] |
| Windows version / build | [OS DETAILS] |
| SQL LocalDB version | [VERSION OR NOT APPLICABLE] |
| Account role | [CASHIER / MANAGER / HEAD / NOT APPLICABLE] |
| Requirement / test case | [FR-ID AND TC-ID] |
| Preconditions | [TEST PROFILE AND SYNTHETIC FIXTURE] |
| Steps to reproduce | 1. [STEP]  2. [STEP]  3. [STEP] |
| Expected result | [OBSERVABLE RESULT] |
| Actual result | [OBSERVED RESULT] |
| Reproducible | [YES / NO / INTERMITTENT, WITH COUNT] |
| Severity | [BLOCKER / HIGH / MEDIUM / LOW] |
| Priority | [P1 / P2 / P3 / P4] |
| Evidence path | [RESTRICTED SCREENSHOT / LOG / TEST OUTPUT] |
| Owner | [ROLE AND NAME] |
| Status | [OPEN / IN PROGRESS / FIXED / RETEST / CLOSED / DEFERRED] |
| Fix commit | [COMMIT, IF ANY] |
| Retest build and result | [VERSION, STEPS, OBSERVED RESULT] |
| Closed by and date | [REAL REVIEWER AND DATE] |

### Severity guide

- Blocker prevents installation or causes unrecoverable loss or corruption of business data.
- High prevents a required role or workflow from completing with no safe workaround.
- Medium affects a required task but a safe workaround exists.
- Low is a visual or convenience issue with no material data or workflow effect.

Do not record a defect as fixed until a second run verifies it on the stated build. Keep the original report and add retest evidence.