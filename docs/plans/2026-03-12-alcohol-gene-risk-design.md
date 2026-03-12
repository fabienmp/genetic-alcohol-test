# Alcohol Risk Gene App — Design Document

**Date:** 2026-03-12
**Status:** Approved
**Type:** Single-file web application

---

## Overview

A single `index.html` file that assesses a user's genetic alcohol risk across 7 well-researched genes. Runs entirely in the browser — no server, no internet required, no data ever leaves the user's machine.

---

## The 7 Genes

| Gene | rsID | Pathway | What It Measures |
|------|------|---------|-----------------|
| OPRM1 | rs1799971 | Reward | Pleasure/euphoria intensity from alcohol |
| ADH1B | rs1229984 | Metabolism | How fast alcohol is broken down |
| ALDH2 | rs671 | Metabolism | Acetaldehyde buildup — flushing & cancer risk if drinking |
| COMT | rs4680 | Dopamine/Stress | Stress-driven drinking tendency |
| GABRA2 | rs279858 | GABA/Anxiety | Anxiety relief from alcohol, dependence susceptibility |
| DRD2 | rs1800497 | Dopamine Reward | Craving strength, reward sensitivity |
| SLC6A4 | rs4795541 | Serotonin/Stress | Emotional drinking, stress-induced alcohol use |

---

## App Flow

### Screen 1 — Welcome
- App name and brief description
- Privacy notice: "Your data never leaves this browser"
- Two entry paths:
  - **Upload 23andMe file**
  - **Answer questions manually**

---

### Screen 2A — File Upload Path
- Drag-and-drop zone for 23andMe `.txt` raw data file
- JavaScript parses file locally, looks up 7 rsIDs automatically
- Collapsible guide: "How to export your raw data from 23andMe / AncestryDNA / MyHeritage" with step-by-step instructions
- Shows which variants were found vs. not found
- Gracefully handles missing rsIDs (marks as unknown, excluded from scoring)

---

### Screen 2B — Manual Questionnaire Path
- One gene at a time, step-by-step flow (progress indicator shown)
- Questions written in plain English — no genetics knowledge required
- Example questions:
  - ALDH2: "Do you flush red or feel sick after drinking alcohol?"
  - OPRM1: "Do you feel a strong rush of pleasure or euphoria when you drink?"
  - ADH1B: "Do you seem to metabolize alcohol faster or slower than most people?"
- Each step has an expandable "How to look this up on 23andMe" tip with exact navigation steps and what to look for

---

### Screen 3 — Results

**Per-gene cards (7 cards):**
- Gene name + rsID + variant found
- Plain-English explanation of what that variant means for alcohol risk
- Individual risk indicator: Low / Moderate / Elevated / High

**Overall Risk Score:**
- Numeric score 0–100
- Label thresholds:
  - Low: 0–25
  - Moderate: 26–50
  - Elevated: 51–75
  - High: 76–100
- Weighted scoring:
  - Metabolism genes (ADH1B, ALDH2): highest weight (these have strongest effect sizes)
  - Reward/dopamine genes (OPRM1, DRD2): high weight
  - GABA gene (GABRA2): medium weight
  - Stress/serotonin genes (COMT, SLC6A4): lower weight

**Summary paragraph:**
- 2–3 sentence personalized interpretation combining their specific variant combination

**Action buttons:**
- 📋 **Copy Summary** — copies plain-text report to clipboard
- 📧 **Email Myself** — opens default email client (mailto:) with full report pre-filled in body. No external service. No data sent anywhere.

**Disclaimer:**
- "This tool is for educational purposes only. It is not a medical diagnosis. Consult a healthcare provider before making any health decisions."

---

## Technical Architecture

- **Delivery:** Single `index.html` file — embedded CSS and JavaScript, no external files
- **Framework:** Vanilla JS + HTML + CSS (no React, no CDN, no npm)
- **Parsing:** 23andMe raw data is tab-separated (rsid, chromosome, position, genotype) — parsed with JS split/map
- **Scoring:** Hardcoded risk weights per variant, fully transparent in source code
- **Privacy:** No localStorage, no cookies, no network requests, no tracking
- **Compatibility:** Works in any modern browser, works completely offline
- **Sharing:** The file itself can be shared — just send `index.html`

---

## Scoring Logic (Draft Weights)

Each gene variant contributes a risk delta (-10 to +20 points) to the base score of 0:

| Gene | Low-risk variant | High-risk variant | Weight |
|------|-----------------|------------------|--------|
| ADH1B | Fast metabolizer (rs1229984 A) | Slow metabolizer (rs1229984 G) | 20 pts |
| ALDH2 | Normal (rs671 G/G) | Deficient (rs671 A allele) | 20 pts |
| OPRM1 | A/A | G allele present | 15 pts |
| DRD2 | No Taq1A (C/C) | Taq1A present (T allele) | 15 pts |
| GABRA2 | Low-risk allele | High-risk allele | 15 pts |
| COMT | Val/Val (fast COMT) | Met allele present | 10 pts |
| SLC6A4 | L/L homozygous | S allele present | 10 pts |

Total max: 105 → normalized to 100

---

## File Structure

```
alcohol-gene-risk/
├── index.html          (the entire app)
└── docs/
    └── plans/
        └── 2026-03-12-alcohol-gene-risk-design.md
```
