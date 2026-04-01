# CLAUDE.md — CalLINKS Pathways Training Platform

## Project Purpose

This is the **CalLINKS Pathways CCH Training Platform** — an MVP training system for onboarding Community-Based Organizations (CBOs) into the CalLINKS Community Care Hub. CalLINKS is a California Medicaid (CalAIM) initiative operating across Merced, Monterey, San Benito, and San Joaquin counties under a PATH CITED grant.

The MVP demonstrates the training system internally. It will become a live, public-facing system for training CBO staff on ECM/CS program requirements, compliance, and platform operations.

See `SPEC.md` for full program context and requirements. See `MODULES.md` for the complete 15-module training catalog.

---

## Current File Structure

```
/
├── CLAUDE.md              ← You are here
├── SPEC.md                ← Program context and full requirements
├── MODULES.md             ← All 15 modules: owner, duration, phase, status
├── index.html             ← Training Center Hub (main landing page)
├── ecm-core-services.html ← M01: ECM 7 Core Services (60-min interactive module — COMPLETE)
├── dashboard.html         ← CBO Training & Performance Dashboard (COMPLETE)
└── assets/
    └── (future: images, shared CSS, shared JS)
```

The MVP is **three standalone HTML files** with no build step, no framework, and no backend. Everything runs in the browser. State persists via `localStorage`.

---

## Tech Stack

- **Vanilla HTML, CSS, JavaScript** — no framework, no bundler, no build step
- **Google Fonts** — DM Serif Display (headings) + DM Sans (body), loaded via CDN
- **localStorage** — all state persistence (progress, quiz scores, completion flags)
- **No external JS libraries** — all charts, UI, and interactions are hand-coded CSS/JS
- To serve locally: `python3 -m http.server 8080` or any static file server

---

## Design System — YOU MUST FOLLOW THIS EXACTLY

```css
--navy:        #1B3A6B   /* Primary brand — dominant color */
--navy-deep:   #112448   /* Nav bar, darkest surfaces */
--teal:        #2A8FA4   /* CalLINKS accent, CTAs, progress */
--teal-light:  #3AAFCA   /* Hover states, highlights */
--teal-pale:   #D6EEF3   /* Teal backgrounds, badges */
--gold:        #E8A020   /* Sprite-led modules, warnings */
--gold-pale:   #FEF3DC
--green:       #2E8B4A   /* Success, complete, passing */
--green-pale:  #E4F4EB
--red:         #C0392B   /* Errors, failures, CAP required */
--red-pale:    #FDECEA
```

**Typography:** DM Serif Display for all headings/titles, DM Sans for all body text.

**Owner distinction:** CalLINKS-led content = teal badges. Sprite-led content = gold badges.

**No em-dashes** anywhere in the UI or content. Use commas, colons, or rephrase.

---

## What Is Already Built

### `index.html` — Training Hub
- 15-module catalog grid with filter/search, lock states, owner badges, status pills
- Right sidebar: 5-phase pathway tracker, announcements, cert preview, resources
- Module detail modals with direct launch links
- Hero with live progress stats from localStorage
- Bottom: 5-phase onboarding timeline with module chips
- All 15 modules defined in JS `MODULES` array — DO NOT change module IDs

### `ecm-core-services.html` — M01 ECM 7 Core Services (60 min)
- 10-section layout: intro + 7 service sections + 10-question final assessment + certificate
- Left sidebar with live section progress, sticky header with elapsed timer
- Each service section: policy content, highlight cards, callouts (policy/warning/tip), scenario exercise, knowledge check
- Final assessment: auto-advance on answer, 1.2s delay, 80% passing threshold
- Certificate of completion generated on pass, printed or saved
- Saves to localStorage: `ecm_module_complete`, `ecm_module_score`, `ecm_module_date`

### `dashboard.html` — CBO Performance Dashboard
- 6 KPI cards, CLR bar chart, CBO readiness heatmap, training compliance matrix
- Active alerts panel, hub training donut chart, full compliance summary table
- Period selector (Q1 2026 / Q4 2025 / Q3 2025) — mocked data, ready for real data hookup

---

## What Needs to Be Built Next

Priority order:

1. **M02: CalAIM Policy & Compliance** — new HTML file `module-caliam-policy.html`
2. **M11: HIPAA & Data Privacy** — `module-hipaa.html`
3. **M14: Trauma-Informed Care / MI** — `module-trauma-informed.html`
4. **M03: Community Supports Housing Trio** — `module-community-supports.html`
5. **Shared CSS/JS** — extract common styles into `assets/callinks.css` and `assets/callinks.js`
6. **Progress persistence improvements** — unified localStorage schema across all modules
7. **Print-ready certificate** — shared cert component usable by all modules
8. **Backend/auth layer** — when moving to production (out of scope for MVP)

See `MODULES.md` for full catalog. Build modules in Phase 1 first (available now), then Phase 3.

---

## Module File Conventions

Every new module file MUST follow this pattern:

```
module-[kebab-id].html

Header: fixed 56px, CalLINKS branding, back link to index.html, elapsed timer
Left sidebar: fixed 300px, section list with progress fill, section nav
Main content: margin-left 300px, max-width calc(100% - 300px), 36px padding
```

**Required sections in every module:**
1. Introduction pane (learning objectives, policy reference, time/format chips)
2. Content sections (vary by module — follow SPEC.md content guidance)
3. Final assessment (10 questions, 80% threshold, auto-advance)
4. Certificate pane (reuse exact cert-card pattern from ecm-core-services.html)

**localStorage keys for each module:**
```js
`callinks_module_${moduleId}_complete`  // 'true'
`callinks_module_${moduleId}_score`     // e.g. '90'
`callinks_module_${moduleId}_date`      // e.g. '4/1/2026'
```

---

## Content Standards — IMPORTANT

- All policy content must reference real DHCS APLs where applicable (APL 23-032 for ECM, APL 21-017 for CS)
- Scenario exercises: always present 3 choices — one clearly correct, two plausible-but-wrong
- Knowledge check feedback: always explain WHY the correct answer is right, not just confirm it
- Quiz questions: cover policy, documentation standards, and real-world application — not trivia
- Tone: professional, direct, accessible. Avoid jargon without explanation. Never condescending.
- All content must align with CalAIM ECM/CS requirements

---

## Commands

```bash
# Serve locally
python3 -m http.server 8080

# Validate HTML
npx html-validate index.html ecm-core-services.html dashboard.html

# Check for broken links between pages
grep -r "href=" *.html | grep -v "http" | grep -v "#"
```

---

## When Compacting

Preserve: current file structure, design system tokens, module ID list from MODULES.md, localStorage key schema, and the list of what's been built vs what's pending.
