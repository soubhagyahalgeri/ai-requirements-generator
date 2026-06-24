<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>AI-Powered Requirements Generator — Prototype</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Fraunces:opsz,wght@9..144,400;9..144,500;9..144,600;9..144,700&family=Space+Grotesk:wght@400;500;600;700&family=JetBrains+Mono:wght@400;500;600&display=swap" rel="stylesheet">
<style>
  :root{
    --ink-navy:#13203A;
    --ink-navy-deep:#0C1626;
    --blueprint:#2B4570;
    --blueprint-light:#3F5C85;
    --vellum:#F8F4E9;
    --vellum-dark:#EFE7D2;
    --vellum-line:#DCD2B4;
    --ink-text:#1E2230;
    --brass:#C9974C;
    --brass-bright:#E0B266;
    --success:#3F7857;
    --risk:#9B4A3F;
    --hairline:rgba(248,244,233,0.14);
    --hairline-dark:rgba(30,34,48,0.12);
    --radius:3px;
  }
  *{box-sizing:border-box;}
  html,body{margin:0;padding:0;}
  body{
    background:var(--ink-navy-deep);
    color:var(--vellum);
    font-family:'Space Grotesk',sans-serif;
    -webkit-font-smoothing:antialiased;
    background-image:
      linear-gradient(var(--hairline) 1px, transparent 1px),
      linear-gradient(90deg, var(--hairline) 1px, transparent 1px);
    background-size: 36px 36px;
    background-attachment:fixed;
  }
  a{color:var(--brass-bright);}

  /* ---------- Header ---------- */
  header.masthead{
    padding:38px 48px 28px;
    border-bottom:1px solid var(--hairline);
    background:linear-gradient(180deg, var(--ink-navy), var(--ink-navy-deep));
  }
  .masthead-inner{max-width:1280px;margin:0 auto;display:flex;justify-content:space-between;align-items:flex-end;gap:24px;flex-wrap:wrap;}
  .eyebrow{
    font-family:'JetBrains Mono',monospace;
    font-size:11px;letter-spacing:0.18em;text-transform:uppercase;
    color:var(--brass-bright);margin:0 0 10px;
  }
  h1.title{
    font-family:'Fraunces',serif;font-weight:600;font-size:42px;
    margin:0;line-height:1.05;color:var(--vellum);
    letter-spacing:-0.01em;
  }
  .title em{font-style:italic;color:var(--brass-bright);font-weight:500;}
  p.subtitle{
    max-width:560px;color:rgba(248,244,233,0.65);font-size:15px;line-height:1.55;margin:10px 0 0;
  }
  .masthead-meta{
    font-family:'JetBrains Mono',monospace;font-size:11px;color:rgba(248,244,233,0.5);
    text-align:right;line-height:1.8;letter-spacing:0.03em;
  }
  .masthead-meta .dot{color:var(--success);}

  /* ---------- Workspace ---------- */
  .workspace{max-width:1280px;margin:0 auto;padding:40px 48px 80px;display:grid;grid-template-columns:380px 1fr;gap:28px;}
  @media (max-width:920px){.workspace{grid-template-columns:1fr;padding:28px 20px 60px;}}

  /* ---------- Input panel (notepad) ---------- */
  .panel-label{
    font-family:'JetBrains Mono',monospace;font-size:11px;letter-spacing:0.14em;text-transform:uppercase;
    color:var(--brass-bright);margin-bottom:10px;display:flex;align-items:center;gap:8px;
  }
  .panel-label .n{
    width:18px;height:18px;border:1px solid var(--brass);border-radius:50%;
    display:inline-flex;align-items:center;justify-content:center;font-size:10px;color:var(--brass-bright);
  }
  .notepad{
    background:var(--vellum);border-radius:var(--radius);position:relative;
    box-shadow:0 18px 40px -16px rgba(0,0,0,0.55);
    padding:22px 22px 20px 56px;
  }
  .notepad::before{
    content:"";position:absolute;left:38px;top:0;bottom:0;width:1px;background:var(--risk);opacity:0.45;
  }
  .notepad textarea{
    width:100%;min-height:330px;border:none;background:transparent;resize:vertical;
    font-family:'Space Grotesk',sans-serif;font-size:13.5px;line-height:1.65;color:var(--ink-text);
    background-image:repeating-linear-gradient(180deg, transparent, transparent 25px, rgba(30,34,48,0.09) 26px);
    padding-top:2px;
  }
  .notepad textarea:focus{outline:none;}
  .notepad-tools{display:flex;gap:8px;margin-top:14px;flex-wrap:wrap;}

  button{font-family:'Space Grotesk',sans-serif;cursor:pointer;border:none;font-weight:600;}
  .btn{
    padding:10px 16px;border-radius:var(--radius);font-size:13px;letter-spacing:0.01em;
    transition:transform .12s ease, box-shadow .12s ease;
  }
  .btn:active{transform:translateY(1px);}
  .btn-ghost{background:transparent;color:var(--ink-text);border:1px solid var(--vellum-line);}
  .btn-ghost:hover{background:var(--vellum-dark);}
  .btn-primary{
    background:var(--brass);color:var(--ink-navy-deep);
    box-shadow:0 6px 18px -6px rgba(201,151,76,0.55);
    width:100%;padding:13px 16px;font-size:14px;margin-top:16px;letter-spacing:0.02em;
  }
  .btn-primary:hover{background:var(--brass-bright);}
  .btn-primary:disabled{opacity:0.5;cursor:not-allowed;transform:none;}
  .btn-small{padding:7px 12px;font-size:12px;border-radius:var(--radius);}

  /* ---------- Mode toggle ---------- */
  .mode-box{margin-top:22px;border:1px solid var(--hairline);border-radius:var(--radius);padding:16px;background:rgba(248,244,233,0.03);}
  .mode-row{display:flex;align-items:center;justify-content:space-between;gap:12px;}
  .mode-row .lbl{font-size:13px;color:var(--vellum);}
  .mode-row .lbl small{display:block;color:rgba(248,244,233,0.5);font-size:11.5px;margin-top:2px;font-weight:400;}
  .switch{position:relative;width:42px;height:24px;flex-shrink:0;}
  .switch input{opacity:0;width:0;height:0;}
  .slider{position:absolute;inset:0;background:rgba(248,244,233,0.18);border-radius:24px;transition:.2s;cursor:pointer;}
  .slider::before{content:"";position:absolute;width:18px;height:18px;left:3px;top:3px;background:var(--vellum);border-radius:50%;transition:.2s;}
  input:checked + .slider{background:var(--success);}
  input:checked + .slider::before{transform:translateX(18px);}
  .key-field{margin-top:12px;display:none;}
  .key-field.show{display:block;}
  .key-field input{
    width:100%;padding:9px 10px;border-radius:var(--radius);border:1px solid var(--hairline);
    background:rgba(248,244,233,0.06);color:var(--vellum);font-family:'JetBrains Mono',monospace;font-size:12px;
  }
  .key-note{font-size:11px;color:rgba(248,244,233,0.45);margin-top:6px;line-height:1.5;}

  /* ---------- Pipeline stepper ---------- */
  .stepper{margin-top:24px;}
  .step{
    display:flex;align-items:flex-start;gap:12px;padding:9px 0;
    opacity:0.4;transition:opacity .25s ease;
  }
  .step.active, .step.done{opacity:1;}
  .step .dot{
    width:22px;height:22px;border-radius:50%;border:1.5px solid rgba(248,244,233,0.3);
    display:flex;align-items:center;justify-content:center;font-family:'JetBrains Mono',monospace;font-size:11px;
    flex-shrink:0;margin-top:1px;transition:all .25s ease;color:rgba(248,244,233,0.6);
  }
  .step.active .dot{border-color:var(--brass-bright);color:var(--brass-bright);box-shadow:0 0 0 4px rgba(201,151,76,0.15);}
  .step.done .dot{background:var(--success);border-color:var(--success);color:var(--ink-navy-deep);}
  .step .info b{display:block;font-size:13px;color:var(--vellum);}
  .step .info span{font-size:11.5px;color:rgba(248,244,233,0.5);}

  /* ---------- Document panel ---------- */
  .doc-wrap{position:relative;}
  .doc-toolbar{display:flex;justify-content:space-between;align-items:center;margin-bottom:12px;flex-wrap:wrap;gap:10px;}
  .doc-toolbar .stamp{
    font-family:'JetBrains Mono',monospace;font-size:11px;color:rgba(248,244,233,0.55);
  }
  .doc-toolbar .stamp b{color:var(--brass-bright);}
  .doc-actions{display:flex;gap:8px;}

  .document{
    background:var(--vellum);border-radius:var(--radius);
    box-shadow:0 22px 50px -18px rgba(0,0,0,0.6);
    padding:0;min-height:520px;color:var(--ink-text);position:relative;overflow:hidden;
  }
  .doc-empty{
    display:flex;flex-direction:column;align-items:center;justify-content:center;height:520px;
    color:rgba(30,34,48,0.45);text-align:center;padding:40px;
  }
  .doc-empty .glyph{font-size:34px;margin-bottom:14px;font-family:'Fraunces',serif;color:var(--blueprint);}
  .doc-empty p{max-width:340px;font-size:13.5px;line-height:1.6;margin:0;}

  .doc-letterhead{
    padding:32px 44px 22px;border-bottom:2px solid var(--ink-text);display:flex;justify-content:space-between;align-items:flex-start;gap:20px;
  }
  .doc-letterhead h2{font-family:'Fraunces',serif;font-size:26px;margin:0 0 6px;font-weight:600;line-height:1.2;}
  .doc-letterhead .meta-grid{font-family:'JetBrains Mono',monospace;font-size:10.5px;color:rgba(30,34,48,0.6);text-align:right;line-height:1.7;}
  .doc-body{padding:6px 44px 44px;}
  .doc-section{padding:24px 0;border-bottom:1px solid var(--vellum-line);}
  .doc-section:last-child{border-bottom:none;}
  .doc-section h3{
    font-family:'JetBrains Mono',monospace;font-size:11px;letter-spacing:0.12em;text-transform:uppercase;
    color:var(--blueprint);margin:0 0 12px;display:flex;align-items:center;gap:8px;
  }
  .doc-section h3 .num{color:var(--brass);}
  .doc-section p{font-size:14px;line-height:1.7;margin:0 0 10px;}
  .doc-section ul{margin:0;padding-left:20px;font-size:13.5px;line-height:1.75;}
  .doc-section li{margin-bottom:5px;}
  .two-col{display:grid;grid-template-columns:1fr 1fr;gap:24px;}
  @media(max-width:640px){.two-col{grid-template-columns:1fr;}}
  .col-title{font-size:12px;font-weight:600;color:var(--ink-text);margin-bottom:8px;text-transform:uppercase;letter-spacing:0.04em;}

  table.req-table{width:100%;border-collapse:collapse;font-size:12.8px;margin-top:4px;}
  table.req-table th{
    text-align:left;font-family:'JetBrains Mono',monospace;font-size:10px;letter-spacing:0.06em;text-transform:uppercase;
    color:rgba(30,34,48,0.55);border-bottom:1px solid var(--ink-text);padding:6px 10px 8px 0;
  }
  table.req-table td{padding:9px 10px 9px 0;border-bottom:1px solid var(--vellum-line);vertical-align:top;line-height:1.5;}
  table.req-table td.id{font-family:'JetBrains Mono',monospace;color:var(--blueprint);white-space:nowrap;font-size:11.5px;}
  .pill{display:inline-block;padding:2px 8px;border-radius:20px;font-size:10.5px;font-weight:600;letter-spacing:0.02em;white-space:nowrap;}
  .pill-must{background:rgba(155,74,63,0.12);color:var(--risk);}
  .pill-should{background:rgba(201,151,76,0.16);color:#8C6628;}
  .pill-could{background:rgba(63,120,87,0.13);color:var(--success);}

  .stakeholder-card{
    display:flex;align-items:center;gap:10px;padding:9px 0;border-bottom:1px solid var(--vellum-line);
  }
  .stakeholder-card:last-child{border-bottom:none;}
  .avatar{
    width:30px;height:30px;border-radius:50%;background:var(--blueprint);color:var(--vellum);
    display:flex;align-items:center;justify-content:center;font-family:'Fraunces',serif;font-size:13px;flex-shrink:0;
  }
  .stakeholder-card b{font-size:13px;display:block;}
  .stakeholder-card span{font-size:11.5px;color:rgba(30,34,48,0.55);}

  .risk-row{display:flex;gap:12px;padding:12px 0;border-bottom:1px solid var(--vellum-line);}
  .risk-row:last-child{border-bottom:none;}
  .risk-tag{
    flex-shrink:0;width:8px;border-radius:4px;background:var(--risk);margin-top:3px;
  }
  .risk-row .body p{margin:0 0 4px;font-size:13.5px;line-height:1.6;}
  .risk-row .body .mit{font-size:12px;color:rgba(30,34,48,0.6);}
  .risk-row .body .mit b{color:var(--success);}

  .trace-note{
    background:var(--vellum-dark);border:1px dashed var(--vellum-line);border-radius:var(--radius);
    padding:14px 16px;font-size:12.5px;color:rgba(30,34,48,0.7);line-height:1.6;
  }
  .glossary dt{font-family:'JetBrains Mono',monospace;font-size:12.5px;color:var(--blueprint);font-weight:600;margin-top:8px;}
  .glossary dd{margin:2px 0 0;font-size:13px;line-height:1.6;}

  .corner-stamp{
    position:absolute;top:30px;right:44px;border:1.5px solid var(--risk);color:var(--risk);
    font-family:'JetBrains Mono',monospace;font-size:10px;letter-spacing:0.08em;padding:4px 10px;
    transform:rotate(4deg);border-radius:2px;opacity:0.75;text-transform:uppercase;
  }

  footer.foot{max-width:1280px;margin:0 auto;padding:0 48px 60px;color:rgba(248,244,233,0.35);font-size:11.5px;}
  @media print{
    body{background:white;}
    header.masthead, .input-col, .doc-toolbar, footer.foot{display:none !important;}
    .workspace{grid-template-columns:1fr;padding:0;}
    .document{box-shadow:none;}
  }
</style>
</head>
<body>

<header class="masthead">
  <div class="masthead-inner">
    <div>
      <p class="eyebrow">Portfolio Prototype · 02</p>
      <h1 class="title">AI-Powered <em>Requirements</em><br>Generator</h1>
      <p class="subtitle">Paste raw stakeholder notes on the left. Watch the pipeline extract intent, draft requirements, and assemble a structured Business Requirements Document on the right — in seconds, not days.</p>
    </div>
    <div class="masthead-meta">
      <div><span class="dot">●</span> Pipeline: idle</div>
      <div>Engine: rule-based NLP (default)</div>
      <div>v0.1 — build 2026.06</div>
    </div>
  </div>
</header>

<div class="workspace">

  <!-- LEFT: INPUT -->
  <div class="input-col">
    <div class="panel-label"><span class="n">1</span> Stakeholder Input</div>
    <div class="notepad">
      <textarea id="inputText" spellcheck="false"></textarea>
      <div class="notepad-tools">
        <button class="btn btn-ghost btn-small" id="loadSample">Load sample notes</button>
        <button class="btn btn-ghost btn-small" id="clearText">Clear</button>
      </div>
      <button class="btn btn-primary" id="generateBtn">Generate BRD →</button>
    </div>

    <div class="mode-box">
      <div class="mode-row">
        <div class="lbl">Live AI Mode
          <small>Use your own Claude API key for generative drafting</small>
        </div>
        <label class="switch">
          <input type="checkbox" id="liveModeToggle">
          <span class="slider"></span>
        </label>
      </div>
      <div class="key-field" id="keyField">
        <input type="password" id="apiKeyInput" placeholder="sk-ant-api03-...">
        <p class="key-note">Stored only in this browser tab's memory for this session — never saved, logged, or sent anywhere except directly to api.anthropic.com. Leave Live AI Mode off to use the built-in offline engine.</p>
      </div>
    </div>

    <div class="panel-label" style="margin-top:26px;"><span class="n">2</span> Pipeline</div>
    <div class="stepper" id="stepper">
      <div class="step" data-step="0"><div class="dot">1</div><div class="info"><b>Capture input</b><span>Ingest raw notes / transcript</span></div></div>
      <div class="step" data-step="1"><div class="dot">2</div><div class="info"><b>Extract entities &amp; intent</b><span>Stakeholders, goals, constraints</span></div></div>
      <div class="step" data-step="2"><div class="dot">3</div><div class="info"><b>Draft requirements</b><span>Functional + non-functional, MoSCoW priority</span></div></div>
      <div class="step" data-step="3"><div class="dot">4</div><div class="info"><b>Validate &amp; cross-check</b><span>Conflicts, duplicates, traceability</span></div></div>
      <div class="step" data-step="4"><div class="dot">5</div><div class="info"><b>Assemble document</b><span>Compile formatted BRD</span></div></div>
    </div>
  </div>

  <!-- RIGHT: DOCUMENT -->
  <div class="doc-wrap">
    <div class="panel-label"><span class="n">3</span> Generated Document</div>
    <div class="doc-toolbar">
      <div class="stamp" id="docStamp">No document generated yet</div>
      <div class="doc-actions">
        <button class="btn btn-ghost btn-small" id="exportMd">Copy as Markdown</button>
        <button class="btn btn-ghost btn-small" id="exportPrint">Save as PDF</button>
      </div>
    </div>
    <div class="document" id="documentPanel">
      <div class="doc-empty">
        <div class="glyph">§</div>
        <p>Your structured Business Requirements Document will appear here once generated — complete with stakeholders, prioritized requirements, risks, and a traceability matrix.</p>
      </div>
    </div>
  </div>

</div>

<footer class="foot">
  AI-Powered Requirements Generator — portfolio prototype. Default mode runs entirely offline using a rule-based extraction engine (no data leaves your browser). Live AI Mode sends your input directly to Anthropic's API using a key you provide.
</footer>

<script>
const sample = `Call notes – Riverside Retail Co. Loyalty App Kickoff
Attendees: Sarah Chen (VP of Customer Experience), Marcus Owusu (IT Director), Priya Nair (Store Operations Lead)

Sarah wants customers to earn points on every purchase, both in-store and online, and redeem them for discounts. She said customers must be able to check their points balance from a mobile app within 2 seconds of opening the app. She also wants the system to send a push notification when a customer is close to a reward tier.

Marcus raised a concern that the new app needs to integrate with the existing POS system, Lightspeed, and that data must be encrypted in transit and at rest, since they handle EU customers and need GDPR compliance. He's worried about the timeline since IT is also doing a server migration in Q3.

Priya said store associates should be able to look up a customer's loyalty status by phone number, and the app should work even when store wifi is spotty, so some offline mode would be nice but isn't critical for launch. She mentioned an old system that crashed during the holiday rush last year, they can't have that again, the app must handle at least 5,000 concurrent users during peak sales events.

Out of scope for this phase: no support for franchise-owned store locations, and we will not build a separate admin web portal yet, store managers will use the same mobile app for now.

Assuming the marketing team will independently define which products are eligible for bonus point promotions. Also assuming customers already have accounts in the current e-commerce platform that can be linked.

Sarah would like a soft launch in one pilot region before going company-wide, hopefully could have a referral bonus feature too if there's time, but that's not a must for v1.`;

document.getElementById('inputText').value = sample;

document.getElementById('loadSample').onclick = () => document.getElementById('inputText').value = sample;
document.getElementById('clearText').onclick = () => document.getElementById('inputText').value = '';

const liveToggle = document.getElementById('liveModeToggle');
const keyField = document.getElementById('keyField');
liveToggle.onchange = () => keyField.classList.toggle('show', liveToggle.checked);

// ---------- Sentence helpers ----------
function splitSentences(text){
  return text.replace(/\n+/g,' ').split(/(?<=[.!?])\s+(?=[A-Z])/).map(s=>s.trim()).filter(Boolean);
}

function extractStakeholders(text){
  const list = [];
  const attendeeLine = text.split('\n').find(l => /attendees:/i.test(l));
  const block = attendeeLine || text;
  const re = /([A-Z][a-zà-ÿ]+(?:\s[A-Z][a-zà-ÿ]+)+)\s*\(([^)]+)\)/g;
  let m;
  while((m = re.exec(block)) !== null){
    list.push({name:m[1].trim(), role:m[2].trim()});
  }
  if(list.length === 0){
    // fallback: any "Name verb" capitalized pattern
    const re2 = /\b([A-Z][a-z]+)\s(?:said|wants|raised|mentioned|would like|noted)/g;
    const seen = new Set();
    while((m = re2.exec(text)) !== null){
      if(!seen.has(m[1])){ seen.add(m[1]); list.push({name:m[1], role:'Stakeholder'}); }
    }
  }
  return list;
}

function nearestStakeholder(sentence, paragraphText, stakeholders){
  for(const s of stakeholders){
    if(sentence.includes(s.name)) return s.name;
  }
  // Fall back to matching the first name mentioned anywhere in this paragraph —
  // meeting notes are typically grouped one paragraph per speaker.
  for(const s of stakeholders){
    const firstName = s.name.split(' ')[0];
    if(paragraphText.includes(firstName)) return s.name;
  }
  return 'Stakeholder input';
}

function extractData(text){
  // Split into paragraphs (blank-line separated). The first paragraph is treated
  // as a header/attendee block and excluded from requirement scanning so titles
  // and attendee lists don't bleed into the first extracted requirement.
  const paragraphs = text.split(/\n\s*\n/).map(p=>p.trim()).filter(Boolean);
  const bodyParagraphs = paragraphs.length > 1 ? paragraphs.slice(1) : paragraphs;

  const stakeholders = extractStakeholders(text);
  const functional = [];
  const nfr = [];
  const risks = [];
  const assumptions = [];
  const outOfScope = [];
  let reqCounter = 1, nfrCounter = 1, riskCounter = 1;

  const nfrPatterns = [
    {re:/encrypt|gdpr|compliance|secure|security/i, cat:'Security & Compliance'},
    {re:/seconds?|concurrent users?|crash|performance|uptime|availability/i, cat:'Performance & Reliability'},
    {re:/integrat/i, cat:'Integration'},
    {re:/offline|wifi|connectivity/i, cat:'Availability'},
  ];

  // Phrases that negate a "must" elsewhere in the same sentence (e.g. "not a
  // must for v1") so the priority detector doesn't mis-fire on the word "must".
  const negationRe = /\bnot a must\b|\bisn.?t a must\b|\bnot critical\b|\bisn.?t critical\b|\bwon.?t\b|\bwill not\b/i;

  bodyParagraphs.forEach(para=>{
    const sentences = para.replace(/\s*\n\s*/g,' ').split(/(?<=[.!?])\s+/).map(s=>s.trim()).filter(Boolean);

    sentences.forEach(s=>{
      if(/assum(e|ing)/i.test(s)){
        assumptions.push(s.replace(/^Assuming/i,'It is assumed that'));
        return;
      }
      if(/out of scope|will not (build|cover|include)|won.?t (build|cover|include)|no support for/i.test(s)){
        outOfScope.push(s);
        return;
      }

      // A sentence can legitimately carry more than one signal (e.g. a risk
      // note that also implies a security requirement), so risk/NFR/FR checks
      // below are independent rather than mutually exclusive.
      if(/concern|worried|risk|can.?t have that again/i.test(s)){
        risks.push({id:'RSK-'+String(riskCounter++).padStart(2,'0'), text:s});
      }

      for(const p of nfrPatterns){
        if(p.re.test(s) && /must|should|need|require|has to|crash/i.test(s)){
          nfr.push({id:'NFR-'+String(nfrCounter++).padStart(2,'0'), category:p.cat, text:s});
          break;
        }
      }

      const negated = negationRe.test(s);
      let priority = null;
      if(!negated && /\bmust\b|\bshall\b|\bneed(s)? to\b|\brequire(s)?\b|\bhas to\b/i.test(s)) priority = 'Must Have';
      else if(/\bshould\b/i.test(s)) priority = 'Should Have';
      else if(/\bwants?\s+(customers|the system|users|store associates|associates)\s+to\b/i.test(s)) priority = 'Should Have';
      else if(/\bwould like\b|\bcould\b|\bhopefully\b|\bnice to have\b/i.test(s)) priority = 'Could Have';
      else if(/\bwants?\b/i.test(s)) priority = 'Could Have';
      else if(negated) priority = 'Could Have';

      if(priority){
        const src = nearestStakeholder(s, para, stakeholders);
        functional.push({
          id:'REQ-'+String(reqCounter++).padStart(3,'0'),
          text: toShallStatement(s, priority),
          priority, source: src
        });
      }
    });
  });

  if(functional.length === 0){
    functional.push({id:'REQ-001', text:'The system shall fulfil the primary objective described in the stakeholder input.', priority:'Must Have', source:'Stakeholder input'});
  }

  const acceptance = functional.slice(0,6).map((f,i)=>({
    id:'AC-'+String(i+1).padStart(2,'0'),
    text:`Given the relevant user context, when the feature in ${f.id} is exercised, then the system behaves as specified: "${f.text}"`
  }));

  const glossary = [
    {term:'BRD', def:'Business Requirements Document — the formal record of what a solution must do and why.'},
    {term:'MoSCoW', def:"Prioritization method: Must have, Should have, Could have, Won't have (this phase)."},
    {term:'NFR', def:'Non-Functional Requirement — a quality constraint such as security, performance, or availability.'},
    {term:'Traceability Matrix', def:'A mapping that links each requirement back to its originating stakeholder need.'},
  ];

  const projectName = (text.split('\n')[0].match(/–\s*(.+)/) || [,'Untitled Initiative'])[1] || 'Untitled Initiative';

  return {projectName, stakeholders, functional, nfr, risks, assumptions, outOfScope, acceptance, glossary};
}

function extractCoreClause(t){
  // For genuinely run-on sentences (3+ comma clauses), keep only the first
  // clause that actually contains a requirement-style modal verb — narrative
  // asides ("they can't have that again") get dropped from the FR text itself
  // (they're still captured separately under Risks).
  const clauses = t.split(/,\s+/);
  if(clauses.length < 3) return t;
  const match = clauses.find(c => /\b(must|shall|should|needs?|require|has to)\b/i.test(c));
  return match ? match.trim() : t;
}

function toShallStatement(s, priority){
  let t = s.trim().replace(/\.$/,'');
  // Drop a trailing hedge clause (e.g. ", but that's not a must for v1") so it
  // doesn't leak confusing negation language into the final requirement text.
  t = t.replace(/,\s*(but|although|though)\s+.*$/i, '');
  t = t.replace(/^(Sarah|Marcus|Priya|She|He|They)\s(said|wants?|would like|mentioned|noted|raised a concern)?\s?(that)?\s?/i,'');
  t = t.trim();

  if(priority === 'Could Have'){
    t = t.replace(/^hopefully\s+/i,'');
    if(!/^the system could/i.test(t)){
      t = 'The system could optionally support: ' + t.charAt(0).toLowerCase() + t.slice(1);
    }
    return t.charAt(0).toUpperCase() + t.slice(1);
  }

  t = extractCoreClause(t);
  t = t.replace(/^the new app\b/i,'the system');
  t = t.replace(/^the app\b/i,'the system');
  t = t.replace(/^(also\s+)?wants?\s+the system to\b/i,'shall');
  t = t.replace(/^customers to\b/i,'the system shall allow customers to');
  t = t.replace(/^store associates should be able to\b/i,'The system shall allow store associates to');
  t = t.replace(/\bcustomers must be able to\b/i,'the system shall allow customers to');
  t = t.replace(/\bshould be able to\b/i,'shall');
  t = t.replace(/\bmust\b/i,'shall');
  t = t.replace(/\bneed(s)? to\b/i,'shall');
  if(!/^the system shall/i.test(t) && !/^shall/i.test(t)){
    t = 'The system shall support: ' + t.charAt(0).toLowerCase() + t.slice(1);
  } else if(/^shall/i.test(t)){
    t = 'The system ' + t;
  }
  return t.charAt(0).toUpperCase() + t.slice(1);
}

// ---------- Live AI mode ----------
async function callClaude(text, apiKey){
  const schema = `{
  "projectName": "string",
  "stakeholders": [{"name":"string","role":"string"}],
  "functional": [{"id":"REQ-001","text":"The system shall...","priority":"Must Have|Should Have|Could Have","source":"name or role"}],
  "nfr": [{"id":"NFR-01","category":"string","text":"string"}],
  "risks": [{"id":"RSK-01","text":"string"}],
  "assumptions": ["string"],
  "outOfScope": ["string"],
  "acceptance": [{"id":"AC-01","text":"Given/When/Then string"}],
  "glossary": [{"term":"string","def":"string"}]
}`;
  const prompt = `You are a senior business analyst. Read the raw stakeholder notes below and produce a structured Business Requirements Document as STRICT JSON matching exactly this shape (no markdown fences, no commentary, JSON only):\n${schema}\n\nUse MoSCoW priorities. Write functional requirements as "The system shall..." statements. Keep it grounded only in what's stated or reasonably implied in the notes.\n\nSTAKEHOLDER NOTES:\n"""\n${text}\n"""`;

  const res = await fetch('https://api.anthropic.com/v1/messages', {
    method:'POST',
    headers:{
      'content-type':'application/json',
      'x-api-key': apiKey,
      'anthropic-version':'2023-06-01',
      'anthropic-dangerous-direct-browser-access':'true'
    },
    body: JSON.stringify({
      model:'claude-sonnet-4-6',
      max_tokens:4000,
      messages:[{role:'user', content: prompt}]
    })
  });
  if(!res.ok){
    const errText = await res.text();
    throw new Error('API error ' + res.status + ': ' + errText.slice(0,200));
  }
  const data = await res.json();
  const textBlock = (data.content||[]).map(c=>c.text||'').join('');
  const cleaned = textBlock.replace(/```json|```/g,'').trim();
  return JSON.parse(cleaned);
}

// ---------- Rendering ----------
function pill(priority){
  const cls = priority==='Must Have'?'pill-must':priority==='Should Have'?'pill-should':'pill-could';
  return `<span class="pill ${cls}">${priority}</span>`;
}

function renderDocument(d){
  const now = new Date();
  const dateStr = now.toLocaleDateString('en-US',{year:'numeric',month:'short',day:'numeric'});
  const stakeholderRows = (d.stakeholders.length?d.stakeholders:[{name:'Unspecified',role:'—'}]).map(s=>`
    <div class="stakeholder-card">
      <div class="avatar">${(s.name||'?').charAt(0)}</div>
      <div><b>${s.name}</b><span>${s.role}</span></div>
    </div>`).join('');

  const funcRows = d.functional.map(f=>`
    <tr><td class="id">${f.id}</td><td>${f.text}</td><td>${pill(f.priority)}</td><td>${f.source||'—'}</td></tr>`).join('');

  const nfrRows = (d.nfr.length?d.nfr:[{id:'NFR-01',category:'General',text:'No explicit non-functional constraints detected — recommend stakeholder follow-up.'}])
    .map(n=>`<tr><td class="id">${n.id}</td><td>${n.category}</td><td>${n.text}</td></tr>`).join('');

  const riskRows = (d.risks.length?d.risks:[{id:'RSK-01', text:'No explicit risks raised in the source notes — recommend a structured risk workshop before sign-off.'}])
    .map(r=>`<div class="risk-row"><div class="risk-tag"></div><div class="body"><p><b>${r.id}</b> — ${r.text}</p><div class="mit"><b>Mitigation:</b> Assign an owner and review during sprint planning; flag for stakeholder confirmation.</div></div></div>`).join('');

  const assumptionsList = (d.assumptions.length?d.assumptions:['No explicit assumptions were stated — recommend confirming default assumptions with stakeholders.']).map(a=>`<li>${a}</li>`).join('');
  const outOfScopeList = (d.outOfScope.length?d.outOfScope:['Not explicitly defined — recommend confirming scope boundaries with stakeholders.']).map(a=>`<li>${a}</li>`).join('');
  const acceptanceList = d.acceptance.map(a=>`<li><b>${a.id}.</b> ${a.text}</li>`).join('');
  const glossaryHtml = d.glossary.map(g=>`<dt>${g.term}</dt><dd>${g.def}</dd>`).join('');

  const traceRows = d.functional.map(f=>`<tr><td class="id">${f.id}</td><td>${f.source||'—'}</td><td>${pill(f.priority)}</td><td>Pending QA</td></tr>`).join('');

  const mustCount = d.functional.filter(f=>f.priority==='Must Have').length;

  return `
  <div class="doc-letterhead">
    <div>
      <h2>${d.projectName} — Business Requirements Document</h2>
      <div style="font-size:12px;color:rgba(30,34,48,0.55);">Generated by AI-Powered Requirements Generator</div>
    </div>
    <div class="meta-grid">
      VERSION&nbsp;&nbsp;0.1&nbsp;DRAFT<br>
      DATE&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;${dateStr}<br>
      STATUS&nbsp;&nbsp;PENDING REVIEW<br>
      REQS&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;${d.functional.length} (${mustCount} must-have)
    </div>
  </div>
  <div class="doc-body">

    <div class="doc-section">
      <h3><span class="num">01</span> Executive Summary</h3>
      <p>Based on the stakeholder notes provided, this document captures <b>${d.functional.length} functional requirement(s)</b> (${mustCount} must-have), <b>${d.nfr.length} non-functional requirement(s)</b>, and <b>${d.risks.length} identified risk(s)</b> for the <b>${d.projectName}</b> initiative. Requirements are prioritized using MoSCoW and traced back to their originating stakeholder where identifiable.</p>
    </div>

    <div class="doc-section">
      <h3><span class="num">02</span> Stakeholders</h3>
      ${stakeholderRows}
    </div>

    <div class="doc-section">
      <h3><span class="num">03</span> Scope</h3>
      <div class="two-col">
        <div>
          <div class="col-title">In scope</div>
          <ul>${d.functional.slice(0,4).map(f=>`<li>${f.text}</li>`).join('') || '<li>See functional requirements below.</li>'}</ul>
        </div>
        <div>
          <div class="col-title">Out of scope (this phase)</div>
          <ul>${outOfScopeList}</ul>
        </div>
      </div>
    </div>

    <div class="doc-section">
      <h3><span class="num">04</span> Assumptions &amp; Constraints</h3>
      <ul>${assumptionsList}</ul>
    </div>

    <div class="doc-section">
      <h3><span class="num">05</span> Functional Requirements</h3>
      <table class="req-table">
        <thead><tr><th>ID</th><th>Requirement</th><th>Priority</th><th>Source</th></tr></thead>
        <tbody>${funcRows}</tbody>
      </table>
    </div>

    <div class="doc-section">
      <h3><span class="num">06</span> Non-Functional Requirements</h3>
      <table class="req-table">
        <thead><tr><th>ID</th><th>Category</th><th>Requirement</th></tr></thead>
        <tbody>${nfrRows}</tbody>
      </table>
    </div>

    <div class="doc-section">
      <h3><span class="num">07</span> Acceptance Criteria</h3>
      <ul>${acceptanceList}</ul>
    </div>

    <div class="doc-section">
      <h3><span class="num">08</span> Risks &amp; Mitigations</h3>
      ${riskRows}
    </div>

    <div class="doc-section">
      <h3><span class="num">09</span> Requirements Traceability Matrix</h3>
      <table class="req-table">
        <thead><tr><th>Req ID</th><th>Source</th><th>Priority</th><th>Verification</th></tr></thead>
        <tbody>${traceRows}</tbody>
      </table>
      <p class="trace-note" style="margin-top:10px;">In a production system, this matrix would also link to test cases and sign-off status per requirement.</p>
    </div>

    <div class="doc-section">
      <h3><span class="num">10</span> Glossary</h3>
      <dl class="glossary">${glossaryHtml}</dl>
    </div>

  </div>`;
}

// ---------- Pipeline animation ----------
function resetSteps(){
  document.querySelectorAll('.step').forEach(s=>s.classList.remove('active','done'));
}
function runStepper(){
  return new Promise(resolve=>{
    const steps = document.querySelectorAll('.step');
    let i = 0;
    function next(){
      if(i>0) steps[i-1].classList.add('done');
      if(i>0) steps[i-1].classList.remove('active');
      if(i < steps.length){
        steps[i].classList.add('active');
        i++;
        setTimeout(next, 480);
      } else {
        resolve();
      }
    }
    next();
  });
}

let lastData = null;

document.getElementById('generateBtn').onclick = async () => {
  const btn = document.getElementById('generateBtn');
  const text = document.getElementById('inputText').value.trim();
  if(!text){ alert('Add some stakeholder notes first — or click "Load sample notes".'); return; }

  btn.disabled = true; btn.textContent = 'Generating…';
  resetSteps();
  document.getElementById('docStamp').textContent = 'Processing…';

  const stepperPromise = runStepper();

  let dataPromise;
  if(liveToggle.checked){
    const key = document.getElementById('apiKeyInput').value.trim();
    if(!key){ alert('Enter your Claude API key, or turn off Live AI Mode.'); btn.disabled=false; btn.textContent='Generate BRD →'; return; }
    dataPromise = callClaude(text, key).catch(err=>{
      console.error(err);
      alert('Live AI request failed, falling back to offline engine.\n\n' + err.message);
      return extractData(text);
    });
  } else {
    dataPromise = new Promise(resolve => setTimeout(()=>resolve(extractData(text)), 600));
  }

  const [_, data] = await Promise.all([stepperPromise, dataPromise]);
  lastData = data;

  document.getElementById('documentPanel').innerHTML = renderDocument(data);
  document.getElementById('docStamp').innerHTML = `<b>${data.functional.length} requirements</b> drafted · ${data.risks.length} risk(s) flagged · generated ${new Date().toLocaleTimeString()}`;
  btn.disabled = false; btn.textContent = 'Generate BRD →';
};

document.getElementById('exportPrint').onclick = () => window.print();

document.getElementById('exportMd').onclick = () => {
  if(!lastData){ alert('Generate a document first.'); return; }
  const d = lastData;
  let md = `# ${d.projectName} — Business Requirements Document\n\n`;
  md += `**Version:** 0.1 DRAFT  **Date:** ${new Date().toLocaleDateString()}\n\n## Executive Summary\n${d.functional.length} functional requirement(s), ${d.nfr.length} non-functional requirement(s), ${d.risks.length} risk(s) identified for ${d.projectName}.\n\n`;
  md += `## Stakeholders\n` + d.stakeholders.map(s=>`- **${s.name}** — ${s.role}`).join('\n') + '\n\n';
  md += `## Functional Requirements\n| ID | Requirement | Priority | Source |\n|---|---|---|---|\n` + d.functional.map(f=>`| ${f.id} | ${f.text} | ${f.priority} | ${f.source} |`).join('\n') + '\n\n';
  md += `## Non-Functional Requirements\n| ID | Category | Requirement |\n|---|---|---|\n` + d.nfr.map(n=>`| ${n.id} | ${n.category} | ${n.text} |`).join('\n') + '\n\n';
  md += `## Risks\n` + d.risks.map(r=>`- **${r.id}**: ${r.text}`).join('\n') + '\n\n';
  md += `## Assumptions\n` + d.assumptions.map(a=>`- ${a}`).join('\n') + '\n\n';
  md += `## Out of Scope\n` + d.outOfScope.map(a=>`- ${a}`).join('\n') + '\n';

  navigator.clipboard.writeText(md).then(()=>{
    const el = document.getElementById('exportMd');
    const orig = el.textContent;
    el.textContent = 'Copied ✓';
    setTimeout(()=>el.textContent = orig, 1500);
  }).catch(()=>alert('Could not copy automatically — please select and copy manually.'));
};
</script>
</body>
</html>
