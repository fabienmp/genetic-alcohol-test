# Alcohol Gene Risk App — Implementation Plan

> **For Claude:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task.

**Goal:** Build a single `index.html` file that assesses alcohol risk from 7 genes, supports 23andMe file upload or manual questionnaire, and emails results via mailto:.

**Architecture:** Vanilla HTML/CSS/JS in one self-contained file. No frameworks, no CDN, no external requests. Three screens (Welcome → Input → Results) rendered by toggling CSS visibility. Gene data, scoring weights, and rsID lookup table are all hardcoded constants at the top of the script.

**Tech Stack:** HTML5, CSS3, Vanilla JavaScript (ES6+). No build step. Open `index.html` directly in any browser.

---

## Gene Reference (hardcoded constants)

```javascript
const GENES = [
  {
    id: 'OPRM1', rsid: 'rs1799971', pathway: 'Reward',
    question: 'Do you feel a strong rush of pleasure or euphoria when you drink alcohol?',
    tip23: 'On 23andMe: Browse Raw Data → search "rs1799971"',
    variants: {
      'A;A': { risk: 0,  label: 'Low',      text: 'Standard opioid receptor function. Alcohol reward is typical.' },
      'A;G': { risk: 10, label: 'Moderate', text: 'One copy of G allele. Slightly heightened alcohol reward response.' },
      'G;G': { risk: 15, label: 'Elevated', text: 'Two G alleles. Stronger euphoric response to alcohol — higher dependence risk.' },
    },
    weight: 15
  },
  {
    id: 'ADH1B', rsid: 'rs1229984', pathway: 'Metabolism',
    question: 'Do you feel alcohol effects more slowly than most people, or need more drinks to feel the same effect?',
    tip23: 'On 23andMe: Browse Raw Data → search "rs1229984"',
    variants: {
      'A;A': { risk: 20, label: 'High',     text: 'Slow alcohol metabolism. Alcohol stays in your system longer, increasing consumption and dependence risk.' },
      'A;G': { risk: 10, label: 'Moderate', text: 'Intermediate metabolism speed.' },
      'G;G': { risk: 0,  label: 'Low',      text: 'Fast metabolism. Alcohol clears quickly, reducing dependence risk.' },
    },
    weight: 20
  },
  {
    id: 'ALDH2', rsid: 'rs671', pathway: 'Metabolism',
    question: 'Do you flush red, feel nauseous, or get a fast heartbeat when drinking alcohol?',
    tip23: 'On 23andMe: Browse Raw Data → search "rs671"',
    variants: {
      'G;G': { risk: 0,  label: 'Low',      text: 'Normal acetaldehyde metabolism. Standard alcohol tolerance.' },
      'A;G': { risk: 15, label: 'Elevated', text: 'One deficient ALDH2 copy. Acetaldehyde builds up — flushing, nausea. Reduced dependence risk but higher cancer risk if you drink.' },
      'A;A': { risk: 20, label: 'High',     text: 'Severely deficient ALDH2. Strong flushing reaction. Drinking carries significant health risks.' },
    },
    weight: 20
  },
  {
    id: 'COMT', rsid: 'rs4680', pathway: 'Dopamine/Stress',
    question: 'Do you tend to drink more when you are stressed, anxious, or under pressure?',
    tip23: 'On 23andMe: Browse Raw Data → search "rs4680"',
    variants: {
      'G;G': { risk: 0,  label: 'Low',      text: 'Val/Val — fast dopamine clearance. Stable stress response, lower stress-drinking tendency.' },
      'A;G': { risk: 5,  label: 'Low',      text: 'Val/Met — intermediate dopamine regulation.' },
      'A;A': { risk: 10, label: 'Moderate', text: 'Met/Met — slower dopamine clearance. Higher prefrontal dopamine, greater stress sensitivity and stress-driven drinking risk.' },
    },
    weight: 10
  },
  {
    id: 'GABRA2', rsid: 'rs279858', pathway: 'GABA/Anxiety',
    question: 'Does alcohol make you feel significantly calmer or more relaxed than it seems to for other people?',
    tip23: 'On 23andMe: Browse Raw Data → search "rs279858"',
    variants: {
      'G;G': { risk: 0,  label: 'Low',      text: 'Low-risk GABRA2 variant. Standard GABA receptor response to alcohol.' },
      'A;G': { risk: 8,  label: 'Moderate', text: 'One risk allele. Slightly enhanced anxiety relief from alcohol.' },
      'A;A': { risk: 15, label: 'Elevated', text: 'High-risk GABRA2 variant. Alcohol provides strong anxiety relief — significant dependence susceptibility.' },
    },
    weight: 15
  },
  {
    id: 'DRD2', rsid: 'rs1800497', pathway: 'Dopamine Reward',
    question: 'Do you find yourself thinking about or craving alcohol more than you think most people do?',
    tip23: 'On 23andMe: Browse Raw Data → search "rs1800497"',
    variants: {
      'C;C': { risk: 0,  label: 'Low',      text: 'No Taq1A variant. Normal dopamine receptor density, standard reward sensitivity.' },
      'C;T': { risk: 10, label: 'Moderate', text: 'One Taq1A allele. Reduced D2 receptor density, increased craving susceptibility.' },
      'T;T': { risk: 15, label: 'Elevated', text: 'Two Taq1A alleles. Significantly reduced D2 receptors — strong craving and dependence risk.' },
    },
    weight: 15
  },
  {
    id: 'SLC6A4', rsid: 'rs4795541', pathway: 'Serotonin/Stress',
    question: 'Do you tend to drink more when you are feeling emotionally low, lonely, or going through difficult life events?',
    tip23: 'On 23andMe: Browse Raw Data → search "rs4795541"',
    variants: {
      'ins;ins': { risk: 0,  label: 'Low',      text: 'L/L — long/long serotonin transporter. Resilient stress response, lower emotional drinking tendency.' },
      'del;ins': { risk: 5,  label: 'Low',      text: 'L/S — intermediate serotonin regulation.' },
      'del;del': { risk: 10, label: 'Moderate', text: 'S/S — short/short variant. Higher stress sensitivity and emotional drinking risk.' },
    },
    weight: 10
  }
];
```

---

### Task 1: HTML skeleton with three screens

**Files:**
- Create: `index.html`

**Step 1: Create the file with three screens**

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Alcohol Risk Gene Assessment</title>
  <style>
    /* styles go here in Task 2 */
  </style>
</head>
<body>

  <!-- SCREEN 1: Welcome -->
  <div id="screen-welcome" class="screen active">
    <h1>🧬 Alcohol Risk Gene Assessment</h1>
    <p class="subtitle">Understand your genetic predisposition to alcohol risk</p>
    <div class="privacy-badge">🔒 Your data never leaves this browser. Nothing is uploaded.</div>
    <div class="cta-group">
      <button id="btn-upload" class="btn-primary">📁 Upload 23andMe Raw Data</button>
      <button id="btn-manual" class="btn-secondary">✏️ Answer Questions Manually</button>
    </div>
    <input type="file" id="file-input" accept=".txt" style="display:none">
    <div id="upload-guide" class="collapsible hidden">
      <h3>How to export your raw data</h3>
      <p><strong>23andMe:</strong> Account → Settings → 23andMe Data → Download Raw Data</p>
      <p><strong>AncestryDNA:</strong> DNA → Settings → Download Raw DNA Data</p>
      <p><strong>MyHeritage:</strong> DNA → Manage DNA Kits → Download</p>
    </div>
  </div>

  <!-- SCREEN 2: Manual questionnaire -->
  <div id="screen-questionnaire" class="screen hidden">
    <div class="progress-bar"><div id="progress-fill"></div></div>
    <p id="progress-label">Gene 1 of 7</p>
    <div id="question-card">
      <!-- filled dynamically -->
    </div>
    <div class="nav-buttons">
      <button id="btn-prev" class="btn-secondary">← Back</button>
      <button id="btn-next" class="btn-primary">Next →</button>
    </div>
  </div>

  <!-- SCREEN 3: Results -->
  <div id="screen-results" class="screen hidden">
    <h2>Your Genetic Alcohol Risk Report</h2>
    <div id="score-display">
      <div id="score-number">--</div>
      <div id="score-label">--</div>
    </div>
    <div id="gene-cards"></div>
    <p id="summary-text"></p>
    <div class="disclaimer">⚠️ This tool is for educational purposes only. It is not a medical diagnosis. Consult a healthcare provider before making any health decisions.</div>
    <div class="action-buttons">
      <button id="btn-copy" class="btn-secondary">📋 Copy Summary</button>
      <button id="btn-email" class="btn-primary">📧 Email Myself</button>
      <button id="btn-restart" class="btn-link">Start Over</button>
    </div>
  </div>

  <script>
    // JS goes here in Tasks 3-6
  </script>
</body>
</html>
```

**Step 2: Open in browser to verify**
Open `index.html` in Chrome/Firefox. You should see Screen 1 with the two buttons. Screens 2 and 3 should be hidden.

**Step 3: Commit**
```bash
cd /home/fabien/alcohol-gene-risk
git init
git add index.html
git commit -m "feat: initial HTML skeleton with three screens"
```

---

### Task 2: CSS styling

**Files:**
- Modify: `index.html` — fill in the `<style>` block

**Step 1: Add CSS inside `<style>` tag**

```css
*, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

body {
  font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;
  background: #0f172a;
  color: #e2e8f0;
  min-height: 100vh;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 20px;
}

.screen { display: none; max-width: 680px; width: 100%; }
.screen.active { display: block; }
.hidden { display: none !important; }

h1 { font-size: 2rem; margin-bottom: 0.5rem; color: #f1f5f9; }
h2 { font-size: 1.6rem; margin-bottom: 1.5rem; color: #f1f5f9; }
.subtitle { color: #94a3b8; margin-bottom: 1.5rem; font-size: 1.1rem; }

.privacy-badge {
  background: #1e3a2f; border: 1px solid #22c55e; color: #86efac;
  padding: 10px 16px; border-radius: 8px; margin-bottom: 2rem;
  font-size: 0.9rem;
}

.cta-group { display: flex; flex-direction: column; gap: 12px; }

.btn-primary {
  background: #3b82f6; color: white; border: none;
  padding: 14px 24px; border-radius: 10px; font-size: 1rem;
  cursor: pointer; transition: background 0.2s;
}
.btn-primary:hover { background: #2563eb; }

.btn-secondary {
  background: #1e293b; color: #cbd5e1; border: 1px solid #334155;
  padding: 14px 24px; border-radius: 10px; font-size: 1rem;
  cursor: pointer; transition: background 0.2s;
}
.btn-secondary:hover { background: #334155; }

.btn-link { background: none; border: none; color: #64748b; cursor: pointer; text-decoration: underline; font-size: 0.9rem; margin-top: 8px; }

.collapsible { background: #1e293b; border-radius: 10px; padding: 16px; margin-top: 1rem; }

/* Progress bar */
.progress-bar { background: #1e293b; border-radius: 99px; height: 8px; margin-bottom: 8px; }
#progress-fill { background: #3b82f6; height: 100%; border-radius: 99px; transition: width 0.3s; }
#progress-label { color: #64748b; font-size: 0.85rem; margin-bottom: 1.5rem; }

/* Question card */
#question-card { background: #1e293b; border-radius: 14px; padding: 24px; margin-bottom: 1.5rem; }
#question-card h3 { color: #93c5fd; font-size: 0.85rem; text-transform: uppercase; letter-spacing: 0.05em; margin-bottom: 8px; }
#question-card p { font-size: 1.1rem; line-height: 1.6; margin-bottom: 1.5rem; }
.answer-options { display: flex; flex-direction: column; gap: 10px; }
.answer-btn {
  background: #0f172a; border: 1px solid #334155; color: #cbd5e1;
  padding: 12px 16px; border-radius: 8px; text-align: left; cursor: pointer;
  transition: all 0.2s;
}
.answer-btn:hover { border-color: #3b82f6; color: #93c5fd; }
.answer-btn.selected { border-color: #3b82f6; background: #1e3a5f; color: #93c5fd; }
.tip-toggle { color: #475569; font-size: 0.85rem; cursor: pointer; margin-top: 12px; }
.tip-text { color: #64748b; font-size: 0.85rem; margin-top: 8px; font-style: italic; }

.nav-buttons { display: flex; gap: 12px; }

/* Score display */
#score-display { text-align: center; margin-bottom: 2rem; }
#score-number { font-size: 5rem; font-weight: 700; line-height: 1; }
#score-label { font-size: 1.4rem; font-weight: 600; margin-top: 4px; }
.score-low    { color: #4ade80; }
.score-moderate { color: #facc15; }
.score-elevated { color: #fb923c; }
.score-high   { color: #f87171; }

/* Gene cards */
#gene-cards { display: flex; flex-direction: column; gap: 12px; margin-bottom: 1.5rem; }
.gene-card {
  background: #1e293b; border-radius: 12px; padding: 16px;
  border-left: 4px solid #334155;
}
.gene-card.risk-low      { border-left-color: #4ade80; }
.gene-card.risk-moderate { border-left-color: #facc15; }
.gene-card.risk-elevated { border-left-color: #fb923c; }
.gene-card.risk-high     { border-left-color: #f87171; }
.gene-header { display: flex; justify-content: space-between; align-items: baseline; margin-bottom: 6px; }
.gene-name { font-weight: 700; font-size: 1rem; }
.gene-pathway { font-size: 0.75rem; color: #64748b; }
.gene-variant { font-family: monospace; font-size: 0.85rem; color: #94a3b8; margin-bottom: 6px; }
.gene-text { font-size: 0.9rem; color: #cbd5e1; line-height: 1.5; }
.risk-badge { font-size: 0.75rem; font-weight: 600; padding: 2px 8px; border-radius: 99px; }
.risk-badge.Low      { background: #14532d; color: #4ade80; }
.risk-badge.Moderate { background: #713f12; color: #facc15; }
.risk-badge.Elevated { background: #7c2d12; color: #fb923c; }
.risk-badge.High     { background: #7f1d1d; color: #f87171; }

#summary-text { color: #94a3b8; line-height: 1.7; margin-bottom: 1.5rem; font-size: 0.95rem; }
.disclaimer { background: #1e293b; border-radius: 8px; padding: 12px 16px; font-size: 0.8rem; color: #64748b; margin-bottom: 1.5rem; }
.action-buttons { display: flex; flex-direction: column; align-items: center; gap: 10px; }
```

**Step 2: Verify in browser**
Reload `index.html`. Welcome screen should look polished — dark theme, blue buttons, green privacy badge. No layout breaks.

**Step 3: Commit**
```bash
git add index.html
git commit -m "feat: add CSS styling — dark theme, all screens"
```

---

### Task 3: Gene data constants and scoring engine

**Files:**
- Modify: `index.html` — add JS constants and scoring function inside `<script>` tag

**Step 1: Add gene constants and scoring function**

Paste the full `GENES` array from the Gene Reference section at the top of this document into the `<script>` block, then add:

```javascript
function computeScore(results) {
  // results = { OPRM1: 'A;G', ADH1B: 'G;G', ... }
  const MAX_POSSIBLE = GENES.reduce((sum, g) => {
    const maxRisk = Math.max(...Object.values(g.variants).map(v => v.risk));
    return sum + maxRisk;
  }, 0);

  let raw = 0;
  const details = [];

  for (const gene of GENES) {
    const variant = results[gene.id];
    if (!variant || !gene.variants[variant]) {
      details.push({ gene, variant: 'Unknown', risk: 0, label: 'Unknown', text: 'Variant not found or not in database.' });
      continue;
    }
    const v = gene.variants[variant];
    raw += v.risk;
    details.push({ gene, variant, risk: v.risk, label: v.label, text: v.text });
  }

  const score = Math.round((raw / MAX_POSSIBLE) * 100);
  const label = score <= 25 ? 'Low' : score <= 50 ? 'Moderate' : score <= 75 ? 'Elevated' : 'High';
  return { score, label, details };
}
```

**Step 2: Test scoring in browser console**
Open browser console (F12) and run:
```javascript
const r = computeScore({ OPRM1: 'A;A', ADH1B: 'A;A', ALDH2: 'G;G', COMT: 'A;A', GABRA2: 'A;A', DRD2: 'T;T', SLC6A4: 'del;del' });
console.log(r.score, r.label); // Should be 70-90 range, "Elevated" or "High"

const r2 = computeScore({ OPRM1: 'A;A', ADH1B: 'G;G', ALDH2: 'G;G', COMT: 'G;G', GABRA2: 'G;G', DRD2: 'C;C', SLC6A4: 'ins;ins' });
console.log(r2.score, r2.label); // Should be 0, "Low"
```

**Step 3: Commit**
```bash
git add index.html
git commit -m "feat: add gene constants and scoring engine"
```

---

### Task 4: 23andMe file parser

**Files:**
- Modify: `index.html` — add file parsing JS

**Step 1: Add parser function**

```javascript
function parse23andMe(fileText) {
  const rsidMap = {};
  GENES.forEach(g => { rsidMap[g.rsid] = g.id; });

  const results = {};
  const lines = fileText.split('\n');

  for (const line of lines) {
    if (line.startsWith('#') || !line.trim()) continue;
    const parts = line.split('\t');
    if (parts.length < 4) continue;
    const [rsid, , , genotype] = parts;
    if (rsidMap[rsid.trim()]) {
      // Normalize: sort alleles so A;G and G;A are treated the same
      const alleles = genotype.trim().split('').sort().join(';');
      results[rsidMap[rsid.trim()]] = alleles;
    }
  }
  return results;
}
```

**Step 2: Test in browser console**
Create a mock 23andMe string and test:
```javascript
const mock = `# This is a comment
# rsid\tchromosome\tposition\tgenotype
rs1799971\t6\t154360797\tAG
rs1229984\t4\t100239319\tAG
rs671\t12\t111803962\tGG
rs4680\t22\t19951271\tAA
rs279858\t4\t46309344\tAG
rs1800497\t11\t113270828\tCT
rs4795541\t17\t28521966\tii`;

const r = parse23andMe(mock);
console.log(r);
// Expected: { OPRM1: 'A;G', ADH1B: 'A;G', ALDH2: 'G;G', COMT: 'A;A', GABRA2: 'A;G', DRD2: 'C;T', SLC6A4: 'ins;ins' }
```

**Step 3: Wire up file input button**

```javascript
document.getElementById('btn-upload').addEventListener('click', () => {
  document.getElementById('file-input').click();
});

document.getElementById('file-input').addEventListener('change', (e) => {
  const file = e.target.files[0];
  if (!file) return;
  const reader = new FileReader();
  reader.onload = (ev) => {
    const results = parse23andMe(ev.target.result);
    showResults(computeScore(results));
  };
  reader.readAsText(file);
});
```

**Step 4: Verify**
Click "Upload 23andMe Raw Data" — file picker should open. (Full test after results screen is built in Task 6.)

**Step 5: Commit**
```bash
git add index.html
git commit -m "feat: add 23andMe file parser and upload wiring"
```

---

### Task 5: Manual questionnaire

**Files:**
- Modify: `index.html` — add questionnaire state machine JS

**Step 1: Add questionnaire logic**

```javascript
let currentGene = 0;
const manualAnswers = {};

function showQuestionnaire() {
  showScreen('screen-questionnaire');
  currentGene = 0;
  renderQuestion();
}

function renderQuestion() {
  const gene = GENES[currentGene];
  const pct = ((currentGene + 1) / GENES.length) * 100;
  document.getElementById('progress-fill').style.width = pct + '%';
  document.getElementById('progress-label').textContent = `Gene ${currentGene + 1} of ${GENES.length}: ${gene.id}`;

  const card = document.getElementById('question-card');
  const options = Object.entries(gene.variants)
    .map(([key, val]) => `<button class="answer-btn${manualAnswers[gene.id] === key ? ' selected' : ''}" data-key="${key}">${val.label} — ${val.text.split('.')[0]}</button>`)
    .join('');

  card.innerHTML = `
    <h3>${gene.id} · ${gene.pathway}</h3>
    <p>${gene.question}</p>
    <div class="answer-options">${options}</div>
    <p class="tip-toggle" onclick="this.nextElementSibling.classList.toggle('hidden')">💡 How to find this on 23andMe ▾</p>
    <p class="tip-text hidden">${gene.tip23}</p>
  `;

  card.querySelectorAll('.answer-btn').forEach(btn => {
    btn.addEventListener('click', () => {
      card.querySelectorAll('.answer-btn').forEach(b => b.classList.remove('selected'));
      btn.classList.add('selected');
      manualAnswers[gene.id] = btn.dataset.key;
    });
  });

  document.getElementById('btn-prev').style.visibility = currentGene === 0 ? 'hidden' : 'visible';
  document.getElementById('btn-next').textContent = currentGene === GENES.length - 1 ? 'See Results →' : 'Next →';
}

document.getElementById('btn-manual').addEventListener('click', showQuestionnaire);

document.getElementById('btn-next').addEventListener('click', () => {
  if (!manualAnswers[GENES[currentGene].id]) {
    alert('Please select an answer before continuing.');
    return;
  }
  if (currentGene < GENES.length - 1) {
    currentGene++;
    renderQuestion();
  } else {
    showResults(computeScore(manualAnswers));
  }
});

document.getElementById('btn-prev').addEventListener('click', () => {
  if (currentGene > 0) { currentGene--; renderQuestion(); }
});
```

**Step 2: Add showScreen helper**
```javascript
function showScreen(id) {
  document.querySelectorAll('.screen').forEach(s => {
    s.classList.remove('active');
    s.classList.add('hidden');
  });
  const el = document.getElementById(id);
  el.classList.remove('hidden');
  el.classList.add('active');
}
```

**Step 3: Verify in browser**
Click "Answer Questions Manually." Should see Gene 1 of 7 (OPRM1), progress bar at ~14%, three answer options, tip toggle. Clicking Next without selecting should show alert. Selecting an answer and clicking Next should advance to Gene 2.

**Step 4: Commit**
```bash
git add index.html
git commit -m "feat: manual questionnaire with 7-step flow"
```

---

### Task 6: Results screen

**Files:**
- Modify: `index.html` — add showResults function

**Step 1: Add showResults function**

```javascript
function showResults(scoreData) {
  const { score, label, details } = scoreData;
  showScreen('screen-results');

  // Score display
  const scoreEl = document.getElementById('score-number');
  const labelEl = document.getElementById('score-label');
  scoreEl.textContent = score;
  scoreEl.className = `score-${label.toLowerCase()}`;
  labelEl.textContent = label + ' Risk';
  labelEl.className = `score-${label.toLowerCase()}`;

  // Gene cards
  const cardsEl = document.getElementById('gene-cards');
  cardsEl.innerHTML = details.map(d => `
    <div class="gene-card risk-${d.label.toLowerCase()}">
      <div class="gene-header">
        <span class="gene-name">${d.gene.id}</span>
        <span class="gene-pathway">${d.gene.pathway}</span>
        <span class="risk-badge ${d.label}">${d.label}</span>
      </div>
      <div class="gene-variant">Variant: ${d.variant}</div>
      <div class="gene-text">${d.text}</div>
    </div>
  `).join('');

  // Summary
  const highRisk = details.filter(d => d.label === 'High' || d.label === 'Elevated');
  const summaryEl = document.getElementById('summary-text');
  if (score <= 25) {
    summaryEl.textContent = 'Your genetic profile suggests a lower predisposition to alcohol-related risks. This does not mean alcohol is without risk — lifestyle and environment also play major roles.';
  } else if (score <= 50) {
    summaryEl.textContent = `Your genetic profile shows moderate alcohol risk factors, particularly around ${highRisk.map(d => d.gene.id).join(', ')}. Moderate awareness of your drinking patterns is advised.`;
  } else if (score <= 75) {
    summaryEl.textContent = `Your profile shows elevated genetic risk for alcohol dependence or metabolism issues, especially from ${highRisk.map(d => d.gene.id).join(', ')}. Consider discussing these results with a healthcare provider.`;
  } else {
    summaryEl.textContent = `Your genetic profile indicates high risk factors across multiple pathways (${highRisk.map(d => d.gene.id).join(', ')}). This does not mean dependence is inevitable, but awareness and professional guidance are strongly recommended.`;
  }

  // Store for email/copy
  window._lastResults = { score, label, details };
}

document.getElementById('btn-restart').addEventListener('click', () => {
  showScreen('screen-welcome');
});
```

**Step 2: Verify full flow in browser**
Go through manual questionnaire, answer all 7 genes, click "See Results." Should show:
- Score number and colored label
- 7 gene cards with appropriate colors
- Summary paragraph
- Action buttons

**Step 3: Commit**
```bash
git add index.html
git commit -m "feat: results screen with gene cards and risk score"
```

---

### Task 7: Copy and Email actions

**Files:**
- Modify: `index.html` — add copy and email JS

**Step 1: Add buildReportText helper**

```javascript
function buildReportText(score, label, details) {
  const lines = [
    '=== ALCOHOL RISK GENE ASSESSMENT REPORT ===',
    `Overall Risk: ${label} (${score}/100)`,
    '',
    'GENE BREAKDOWN:',
    ...details.map(d => `  ${d.gene.id} (${d.gene.pathway}): ${d.label} — Variant ${d.variant}\n    ${d.text}`),
    '',
    '---',
    'DISCLAIMER: This report is for educational purposes only and is not a medical diagnosis.',
    'Consult a healthcare provider before making any health decisions.',
    '',
    `Generated: ${new Date().toLocaleDateString()}`
  ];
  return lines.join('\n');
}
```

**Step 2: Wire up Copy button**

```javascript
document.getElementById('btn-copy').addEventListener('click', () => {
  const { score, label, details } = window._lastResults;
  const text = buildReportText(score, label, details);
  navigator.clipboard.writeText(text).then(() => {
    document.getElementById('btn-copy').textContent = '✅ Copied!';
    setTimeout(() => { document.getElementById('btn-copy').textContent = '📋 Copy Summary'; }, 2000);
  });
});
```

**Step 3: Wire up Email button**

```javascript
document.getElementById('btn-email').addEventListener('click', () => {
  const { score, label, details } = window._lastResults;
  const text = buildReportText(score, label, details);
  const subject = encodeURIComponent(`My Alcohol Risk Gene Report — ${label} Risk (${score}/100)`);
  const body = encodeURIComponent(text);
  window.location.href = `mailto:?subject=${subject}&body=${body}`;
});
```

**Step 4: Verify**
- Complete the questionnaire and reach results
- Click "Copy Summary" — should show "✅ Copied!" briefly. Paste into a text editor to verify content.
- Click "Email Myself" — default email client should open with subject and body pre-filled.

**Step 5: Commit**
```bash
git add index.html
git commit -m "feat: copy-to-clipboard and mailto email export"
```

---

### Task 8: Upload guide toggle and final polish

**Files:**
- Modify: `index.html` — wire upload guide toggle, fix any visual issues

**Step 1: Wire up the upload guide toggle**

```javascript
// Add a toggle link near the upload button on welcome screen
// Replace the static collapsible in HTML with this wiring:
document.getElementById('btn-upload').insertAdjacentHTML('afterend',
  '<p class="tip-toggle" id="guide-toggle" style="margin-top:12px;color:#475569;font-size:0.85rem;cursor:pointer" onclick="document.getElementById(\'upload-guide\').classList.toggle(\'hidden\')">📖 How to export my raw data ▾</p>'
);
```

**Step 2: Handle missing rsIDs gracefully**
In the `parse23andMe` function result, if fewer than 4 genes are found, show a warning:

```javascript
// After parse23andMe call in file reader:
reader.onload = (ev) => {
  const results = parse23andMe(ev.target.result);
  const found = Object.keys(results).length;
  if (found === 0) {
    alert('No matching gene variants found in this file. Please try manual mode or check that this is a 23andMe raw data file.');
    return;
  }
  if (found < 4) {
    if (!confirm(`Only ${found} of 7 genes were found in your file. Results may be incomplete. Continue anyway?`)) return;
  }
  showResults(computeScore(results));
};
```

**Step 3: Final visual check**
Open in browser and check:
- [ ] Welcome screen looks clean
- [ ] Upload guide toggle works
- [ ] Manual flow steps through all 7 genes
- [ ] Results show score, 7 cards, summary, disclaimer
- [ ] Copy works
- [ ] Email opens mail client
- [ ] Restart returns to welcome screen
- [ ] No console errors (F12)

**Step 4: Final commit**
```bash
git add index.html
git commit -m "feat: upload guide toggle, missing rsID handling, final polish"
```

---

## Done ✅

The app lives entirely in `/home/fabien/alcohol-gene-risk/index.html`.

**To use:** Open `index.html` in any browser. No server needed.

**To share:** Send the `index.html` file directly. Everything is self-contained.
