# CLAUDE.md — CalLINKS Training Center

## Naming

The product is the **CalLINKS Training Center**. The name "CalLINKS Pathways" is retired; do not reintroduce it in interface copy, titles, navigation, footers, or certificates. It may appear only in genuine historical quotations.

## Project Purpose

An MVP training system for onboarding Community-Based Organizations (CBOs) into the CalLINKS Community Care Hub. CalLINKS is a California Medicaid (CalAIM) initiative operating across Merced, Monterey, San Benito, and San Joaquin counties under a PATH CITED grant.

See `SPEC.md` for program context and `MODULES.md` for the 15-module catalog.

## Current State

Static site: `index.html` (Training Hub), `dashboard.html`, and six standalone module pages (`ecm-core-services.html`, `module-caliam-policy.html`, `module-cbo-governance.html`, `module-community-supports.html`, `module-hipaa.html`, `module-trauma-informed.html`). No build step, no framework, no backend. State persists via `localStorage`. GitHub is the active implementation source.

The project is in a **remediation posture**: improve usability, accessibility, visual coherence, and CalLINKS family alignment of what exists. It is not in a feature-construction phase; do not build new modules or features unless explicitly directed.

## Design System

Brand anchors: navy `#1B3A6B`, teal `#2A8FA4`, plus the semantic palette defined in each page's `:root`. These are working anchors, not immutable law: accessible semantic derivatives (e.g. `--teal-text`, `--teal-deep`, `--gold-text`, `--green-text`) are used wherever the literal brand hex would fail contrast. Accessible UI behavior takes precedence over literal token reuse. Never rely on color alone for meaning.

Typography: DM Serif Display for headings, DM Sans for body. Floors for staff-facing text: body ~16px, secondary ~14px, metadata/status 13px minimum, interactive targets 44px minimum. No sub-12px or half-step sizes (11.5px, 12.5px).

Owner distinction: CalLINKS-led = teal badges; Sprite-led = gold badges. Both must keep accessible foreground/background pairs.

Iconography: inline SVG (Lucide-style stroke icons) for functional UI icons; do not reintroduce emoji as the primary icon system.

No em-dashes in UI copy.

## Preserve

Guided progression, module/phase structure, ownership distinction, the policy/warning/tip callout grammar, explanatory answer feedback, scenario-based learning, visible threshold explanations, clear completion concepts, and the product's humane, approachable character.

## Prohibitions

- No React, frameworks, build systems, backends, or authentication
- No AI features
- No invented training content, policy language, or regulated vocabulary
- No PHI or member-level data
- No credentials, secrets, tokens, connection strings, tenant identifiers, or environment values
- No hosting changes, deploys, or publishing without explicit direction (repository is public; treat hosting as a consequential decision)
- Do not change module IDs in the `MODULES` array or the `localStorage` key schema

## Content Standards

- Policy content references real DHCS APLs where applicable (APL 23-032 for ECM, APL 21-017 for CS)
- Scenario exercises: 3 choices — one clearly correct, two plausible-but-wrong
- Feedback always explains WHY the correct answer is right
- Tone: professional, direct, accessible, never condescending

## Commands

```bash
# Serve locally
python3 -m http.server 8080

# Validate HTML
npx html-validate *.html
```
