# SPEC.md — CalLINKS Pathways: Program Context & Platform Requirements

## Program Overview

**CalLINKS Pathways** is a Community Care Hub (CCH) operating under California's CalAIM framework, funded by a PATH CITED grant. The CCH coordinates Enhanced Care Management (ECM) and Community Supports (CS) services for high-need Medi-Cal members across four Central Valley counties: Merced, Monterey, San Benito, and San Joaquin.

**Executive Director:** Patricia (Trish) Alcocer  
**Strategic Program Director:** David Wetherelt  
**Platform:** Sprite Health (CLR, case management, billing)  
**Grant:** PATH CITED (Community of Intervention Training, Evaluation & Dissemination)

The CalLINKS CCH network currently includes 4 active CBOs. The target is 10 CBOs. Training compliance is a prerequisite for CBO participation: no CBO staff may carry active caseloads without completing required training modules.

---

## Key Policy Framework

| Document | Description |
|----------|-------------|
| DHCS APL 23-032 | ECM Program Requirements — primary policy for all ECM training content |
| DHCS APL 21-017 | Community Supports Policy — governs CS/Housing Trio training |
| DHCS APL 24-006 | CCH Roles & Responsibilities |
| DHCS CCH Toolkit | Operational guidance for Community Care Hubs |

All training content must be consistent with these APLs. When writing content, cite the relevant APL.

---

## CalAIM Service Types

**Enhanced Care Management (ECM)**
- Intensive, person-centered care management for highest-need Medi-Cal members
- 7 core services (Module M01): Outreach, Assessment/CMP, Coordination, Health Promotion, Transitional Care, Member/Family Supports, Community Services
- Delivered by ECM Lead Care Managers (must complete M01, M04, M05, M08)
- Billed via HCPCS codes; documented in Sprite

**Community Supports (CS) — Housing Trio**
- Three non-medical housing-related services covered as CS under CalAIM
- Housing Transition Navigation (HTN), Housing Tenancy and Sustainment (HTS), Short-Term Respite
- Subject to MCP authorization and CLR documentation
- Covered in Module M03

---

## 5-Phase CBO Onboarding Journey

| Phase | Name | Duration | Gate |
|-------|------|----------|------|
| 0 | Pre-Screening | 2 Weeks | MOU signed, readiness rubric ≥75% |
| 1 | Orientation | 2 Weeks | Complete M01, M02, M11, M14, M15 |
| 2 | Sprite Training | 1-2 Weeks | Complete M06, pass platform assessment |
| 3 | Operational Training | 2 Weeks | Complete M04, M05, M07, M08 |
| 4 | Go-Live | Ongoing | First caseload assigned, KPI tracking begins |

CBOs are locked from advancing to the next phase until gate requirements are met. This is reflected in module lock states in the UI.

---

## Training Responsibility Split

| Owner | Scope |
|-------|-------|
| CalLINKS Hub | All 15 modules EXCEPT M06 (initial) and M10 (refreshers) |
| Sprite Team | M06: Platform Navigation (initial), M10: Platform Refreshers (ongoing) |

CalLINKS owns all policy, compliance, workflow, and operational training. Sprite owns platform-specific orientation and update training.

---

## CBO Performance Metrics (Dashboard Reference)

The dashboard tracks these KPIs per CBO:

| Metric | Target | Current Hub Avg |
|--------|--------|-----------------|
| CLR Closure Rate | ≥90% | 87% |
| Training Compliance | 100% required modules | 79% |
| Documentation On-Time | ≥95% | 80% |
| Billing Readiness | ≥85% | 61% |
| Audit Readiness Score | ≥80% | 83% |

**CBO Status Definitions:**
- **Active** — All gate requirements met, caseload assigned
- **Monitor** — Performance below threshold in one or more areas, 30-day improvement plan
- **CAP Required** — Corrective Action Plan triggered (CLR <70% or training <50%)

---

## Closed-Loop Referral (CLR) Process

CLR is a core ECM compliance requirement. The full loop:

1. **Referral Created** — ECM provider identifies need, creates referral in Sprite
2. **Sent** — Referral transmitted to CBO within Sprite
3. **Acknowledged** — CBO confirms receipt in Sprite
4. **Service Delivered** — CBO completes service
5. **Confirmed Closed** — ECM provider confirms delivery and closes loop in Sprite

A referral is NOT closed until Step 5. "Sent" is not "closed." DHCS and MCPs measure CLR closure rate as a key ECM performance indicator. This distinction is a core knowledge check in M01 and M07.

---

## Active CBO Roster (Dashboard Mock Data)

| CBO | Status | Members | CLR Rate | Training |
|-----|--------|---------|----------|----------|
| Horizon Health | Active | 67 | 91% | 94% |
| Community Connect | Active | 54 | 84% | 80% |
| Fresh Start Services | Monitor | 38 | 72% | 55% |
| Unity Care Alliance | CAP Required | 27 | 58% | 25% |

---

## localStorage Schema (Unified)

All modules write to this schema. The hub page (`index.html`) reads these keys to update progress.

```js
// Per-module completion
`callinks_module_M01_complete`  → 'true'
`callinks_module_M01_score`     → '90'
`callinks_module_M01_date`      → '4/1/2026'

// Legacy keys (ecm-core-services.html uses these — DO NOT change)
`ecm_module_complete`   → 'true'
`ecm_module_score`      → '90'
`ecm_module_date`       → '4/1/2026'

// Global training state
`callinks_training`     → JSON: { M01: { status, progress }, ... }
```

When building new modules, write BOTH the new unified keys AND map to `callinks_training` JSON so `index.html` progress stats update correctly.

---

## Future Production Requirements (Out of Scope for MVP)

When moving from MVP to production, these will be needed:

- **Authentication** — Single sign-on (SSO) via CalLINKS admin or Google Workspace
- **Backend API** — Replace localStorage with a real database (supabase or similar)
- **Admin Portal** — Hub staff can assign training, view compliance by CBO
- **Certificate Storage** — PDFs stored and retrievable
- **LMS Integration** — TalentLMS API for formal LRS/SCORM compliance tracking
- **Sprite Integration** — CLR and member data fed live into the dashboard
- **Mobile-responsive** — Current MVP is desktop-first; mobile pass needed before launch
- **Accessibility** — WCAG 2.1 AA required for public-facing version

---

## Content Voice & Tone Guidelines

- **Professional, direct, accessible.** These are healthcare workers, not policy specialists.
- **Scenario-based learning is preferred.** Every section should anchor policy to a real member situation.
- **Avoid jargon without explanation.** Define acronyms on first use (ECM, CMP, CLR, SDOH, etc.)
- **No em-dashes anywhere.** Use commas, colons, or rephrase instead.
- **80% threshold is standard** for all module assessments — this is CalLINKS policy, not variable.
- **Correct answer feedback** should always explain the WHY, not just confirm correctness.
- **Plausible-wrong choices** in scenarios should reflect real mistakes CBOs actually make (e.g., closing a referral too early, sharing PHI without consent).
