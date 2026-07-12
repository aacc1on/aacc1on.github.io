<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>hrach@soc:~$ — Hrach Sahakyan // Security Operations</title>
<meta name="description" content="Hrach Sahakyan — SOC Analyst @ SoftConstruct. Blue team, detection engineering, DFIR. Yerevan, Armenia.">
<meta property="og:title" content="Hrach Sahakyan // Security Operations">
<meta property="og:description" content="SOC Analyst. Detection engineering, DFIR, threat hunting.">
<meta property="og:type" content="website">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=JetBrains+Mono:ital,wght@0,400;0,500;0,700;0,800;1,400&display=swap" rel="stylesheet">
<link rel="icon" href="data:image/svg+xml,<svg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 100 100'><rect width='100' height='100' fill='%23050805'/><text y='.9em' x='.1em' font-size='75' fill='%2300F72D' font-family='monospace'>&gt;</text></svg>">

<style>
/* ═══════════════════════════════════════════════════════════
   TOKENS
   ═══════════════════════════════════════════════════════════ */
:root{
  --void:        #050805;   /* background */
  --panel:       #0A0F0A;   /* raised surface */
  --grid:        #0E1A0E;   /* hairlines */
  --phos:        #00F72D;   /* primary phosphor */
  --phos-dim:    #0A8F1E;   /* de-emphasised phosphor */
  --phos-ghost:  #0A3D14;   /* barely-there */
  --amber:       #FFB000;   /* warn / expiring */
  --cyan:        #00D9FF;   /* links / external */
  --red:         #FF3B30;   /* crit */
  --bone:        #C8D4C8;   /* body text */
  --bone-dim:    #6B7A6B;   /* muted */

  --mono: 'JetBrains Mono', ui-monospace, 'SF Mono', Menlo, monospace;

  --gut: clamp(1rem, 4vw, 3.5rem);
  --max: 1120px;
}

*,*::before,*::after{box-sizing:border-box;margin:0;padding:0}

html{scroll-behavior:smooth}

body{
  background:var(--void);
  color:var(--bone);
  font-family:var(--mono);
  font-size:15px;
  line-height:1.65;
  -webkit-font-smoothing:antialiased;
  overflow-x:hidden;
}

/* faint phosphor grid + scanline atmosphere */
body::before{
  content:'';position:fixed;inset:0;pointer-events:none;z-index:1;
  background-image:
    linear-gradient(var(--grid) 1px, transparent 1px),
    linear-gradient(90deg, var(--grid) 1px, transparent 1px);
  background-size:64px 64px;
  opacity:.45;
  mask-image:radial-gradient(ellipse 100% 80% at 50% 0%, #000 20%, transparent 75%);
}
body::after{
  content:'';position:fixed;inset:0;pointer-events:none;z-index:9998;
  background:repeating-linear-gradient(0deg, rgba(0,247,45,.028) 0px, rgba(0,247,45,.028) 1px, transparent 1px, transparent 3px);
  mix-blend-mode:screen;
}

::selection{background:var(--phos);color:var(--void)}

a{color:var(--cyan);text-decoration:none;border-bottom:1px solid transparent;transition:border-color .15s}
a:hover{border-bottom-color:var(--cyan)}
a:focus-visible,button:focus-visible{outline:2px solid var(--phos);outline-offset:3px}

/* ═══════════════════════════════════════════════════════════
   BOOT SEQUENCE
   ═══════════════════════════════════════════════════════════ */
#boot{
  position:fixed;inset:0;z-index:9999;
  background:var(--void);
  padding:var(--gut);
  overflow:hidden;
  display:flex;flex-direction:column;justify-content:flex-end;
  font-size:clamp(11px,1.6vw,13.5px);
  line-height:1.75;
}
#boot.done{
  opacity:0;pointer-events:none;
  transition:opacity .7s ease .3s;
}
#bootlog{white-space:pre-wrap;color:var(--phos-dim)}
#bootlog .ok{color:var(--phos)}
#bootlog .wrn{color:var(--amber)}
#bootlog .ttl{color:var(--bone);font-weight:700}
#bootlog .dim{color:var(--phos-ghost)}

#bootskip{
  position:absolute;top:var(--gut);right:var(--gut);
  background:none;border:1px solid var(--phos-ghost);color:var(--phos-dim);
  font-family:var(--mono);font-size:11px;letter-spacing:.12em;
  padding:.45rem .9rem;cursor:pointer;text-transform:uppercase;
  transition:all .15s;
}
#bootskip:hover{border-color:var(--phos);color:var(--phos);background:rgba(0,247,45,.06)}

/* ═══════════════════════════════════════════════════════════
   MAIN SHELL
   ═══════════════════════════════════════════════════════════ */
#shell{
  position:relative;z-index:2;
  max-width:var(--max);margin:0 auto;padding:0 var(--gut) 6rem;
  opacity:0;
}
#shell.live{animation:fadein .8s ease forwards}
@keyframes fadein{to{opacity:1}}

/* ── status bar (tmux-style, sticky) ────────────────────── */
#statusbar{
  position:sticky;top:0;z-index:50;
  display:flex;align-items:center;gap:1rem;
  margin:0 calc(var(--gut) * -1);padding:.55rem var(--gut);
  background:rgba(5,8,5,.92);
  backdrop-filter:blur(8px);
  border-bottom:1px solid var(--phos-ghost);
  font-size:11px;letter-spacing:.1em;text-transform:uppercase;
  color:var(--phos-dim);
  white-space:nowrap;overflow-x:auto;scrollbar-width:none;
}
#statusbar::-webkit-scrollbar{display:none}
#statusbar .sb-id{
  background:var(--phos);color:var(--void);font-weight:800;
  padding:.2rem .6rem;flex-shrink:0;
}
#statusbar nav{display:flex;gap:1.1rem;margin-left:auto;flex-shrink:0}
#statusbar nav a{color:var(--phos-dim);border:0}
#statusbar nav a:hover,#statusbar nav a.on{color:var(--phos)}
#statusbar nav a::before{content:'[';opacity:0;transition:opacity .12s}
#statusbar nav a::after{content:']';opacity:0;transition:opacity .12s}
#statusbar nav a:hover::before,#statusbar nav a:hover::after,
#statusbar nav a.on::before,#statusbar nav a.on::after{opacity:.5}
#clock{color:var(--bone-dim);flex-shrink:0}

/* ── hero ───────────────────────────────────────────────── */
#hero{padding:clamp(4rem,12vh,8rem) 0 clamp(3rem,8vh,5rem)}
.prompt{color:var(--phos-dim);font-size:13px;margin-bottom:1.2rem}
.prompt b{color:var(--phos);font-weight:500}

h1{
  font-size:clamp(2.1rem,7.5vw,4.6rem);
  font-weight:800;line-height:1.02;letter-spacing:-.02em;
  color:var(--phos);
  text-shadow:0 0 28px rgba(0,247,45,.28);
  margin-bottom:.4rem;
}
h1 .surname{color:var(--bone);text-shadow:none}

.role{
  font-size:clamp(.85rem,2.4vw,1.1rem);
  color:var(--bone);letter-spacing:.05em;
  margin-bottom:2.4rem;
}
.role em{color:var(--phos);font-style:normal}

.hero-meta{
  display:grid;grid-template-columns:repeat(auto-fit,minmax(150px,1fr));
  gap:1px;background:var(--phos-ghost);
  border:1px solid var(--phos-ghost);
  margin-bottom:2.5rem;
}
.hero-meta div{background:var(--void);padding:.9rem 1.1rem}
.hero-meta dt{font-size:10px;letter-spacing:.14em;text-transform:uppercase;color:var(--bone-dim);margin-bottom:.25rem}
.hero-meta dd{font-size:13px;color:var(--phos);font-weight:500}
.hero-meta dd.live::before{
  content:'●';color:var(--phos);margin-right:.4rem;font-size:9px;
  animation:pulse 1.8s ease-in-out infinite;display:inline-block;
}
@keyframes pulse{0%,100%{opacity:1}50%{opacity:.25}}

.cta-row{display:flex;flex-wrap:wrap;gap:.6rem}
.cta{
  display:inline-block;
  border:1px solid var(--phos-dim);color:var(--phos);
  padding:.6rem 1.2rem;font-size:12px;letter-spacing:.1em;
  text-transform:uppercase;font-weight:500;
  transition:all .15s;
}
.cta:hover{background:var(--phos);color:var(--void);border-color:var(--phos)}
.cta.ghost{border-color:var(--phos-ghost);color:var(--bone-dim)}
.cta.ghost:hover{background:var(--bone);color:var(--void);border-color:var(--bone)}

/* ── section chrome (tmux pane) ─────────────────────────── */
section.pane{
  margin-top:clamp(3.5rem,9vh,6rem);
  border:1px solid var(--phos-ghost);
  background:linear-gradient(180deg, rgba(10,15,10,.5), transparent 30%);
  opacity:0;transform:translateY(24px);
  transition:opacity .6s ease, transform .6s ease;
}
section.pane.seen{opacity:1;transform:none}
@media(prefers-reduced-motion:reduce){
  section.pane{opacity:1;transform:none;transition:none}
  html{scroll-behavior:auto}
}

.pane-bar{
  display:flex;align-items:center;gap:.75rem;
  padding:.5rem .9rem;
  border-bottom:1px solid var(--phos-ghost);
  background:var(--panel);
  font-size:11px;letter-spacing:.1em;text-transform:uppercase;
}
.pane-bar .idx{color:var(--void);background:var(--phos-dim);padding:.1rem .45rem;font-weight:700}
.pane-bar .cmd{color:var(--phos)}
.pane-bar .cmd::before{content:'$ ';color:var(--phos-dim)}
.pane-bar .tag{margin-left:auto;color:var(--bone-dim);font-size:10px}
.pane-body{padding:clamp(1.2rem,3.5vw,2.2rem)}

h2{
  font-size:clamp(1.3rem,3.6vw,1.9rem);font-weight:800;
  letter-spacing:-.01em;color:var(--bone);margin-bottom:.4rem;
}
.lede{color:var(--bone-dim);font-size:13.5px;margin-bottom:2rem;max-width:62ch}

/* ── timeline ───────────────────────────────────────────── */
.tl{list-style:none;position:relative}
.tl::before{
  content:'';position:absolute;left:5px;top:8px;bottom:8px;
  width:1px;background:var(--phos-ghost);
}
.tl li{position:relative;padding-left:2rem;padding-bottom:2.2rem}
.tl li:last-child{padding-bottom:0}
.tl li::before{
  content:'';position:absolute;left:0;top:7px;
  width:11px;height:11px;
  border:1px solid var(--phos-dim);background:var(--void);
}
.tl li.now::before{background:var(--phos);border-color:var(--phos);box-shadow:0 0 12px var(--phos)}

.job-h{display:flex;flex-wrap:wrap;align-items:baseline;gap:.5rem .8rem;margin-bottom:.15rem}
.job-h h3{font-size:15.5px;font-weight:700;color:var(--phos)}
.job-h .org{color:var(--bone);font-size:14px}
.job-h .org::before{content:'@ ';color:var(--bone-dim)}
.job-h .when{
  margin-left:auto;font-size:10.5px;letter-spacing:.08em;
  color:var(--bone-dim);text-transform:uppercase;white-space:nowrap;
}
.job-h .when.now{color:var(--phos);border:1px solid var(--phos-ghost);padding:.1rem .5rem}

.bullets{list-style:none;margin-top:.7rem}
.bullets li{
  padding-left:1.1rem;position:relative;
  font-size:13.5px;color:var(--bone);margin-bottom:.35rem;line-height:1.6;
}
.bullets li::before{content:'▸';position:absolute;left:0;color:var(--phos-dim)}
.bullets li b{color:var(--phos);font-weight:500}

.chips{display:flex;flex-wrap:wrap;gap:.3rem;margin-top:.9rem}
.chip{
  font-size:10px;letter-spacing:.06em;
  border:1px solid var(--phos-ghost);color:var(--phos-dim);
  padding:.2rem .5rem;text-transform:uppercase;
}

/* ── E-Guard deep-dive grid ─────────────────────────────── */
.eg-grid{
  display:grid;grid-template-columns:repeat(auto-fit,minmax(255px,1fr));
  gap:1px;background:var(--phos-ghost);border:1px solid var(--phos-ghost);
  margin-top:1.6rem;
}
.eg-cell{background:var(--void);padding:1.1rem 1.2rem;transition:background .18s}
.eg-cell:hover{background:var(--panel)}
.eg-cell h4{
  font-size:11px;letter-spacing:.12em;text-transform:uppercase;
  color:var(--phos);margin-bottom:.55rem;font-weight:700;
}
.eg-cell h4::before{content:'// ';color:var(--phos-ghost)}
.eg-cell p{font-size:12.5px;color:var(--bone-dim);line-height:1.6}
.eg-cell p b{color:var(--bone);font-weight:400}

/* ── projects ───────────────────────────────────────────── */
.proj{
  border:1px solid var(--phos-ghost);
  padding:1.2rem 1.3rem;margin-bottom:1rem;
  transition:border-color .18s, background .18s;
}
.proj:hover{border-color:var(--phos-dim);background:var(--panel)}
.proj:last-child{margin-bottom:0}
.proj-h{display:flex;flex-wrap:wrap;align-items:baseline;gap:.6rem;margin-bottom:.5rem}
.proj-h h3{font-size:14.5px;font-weight:700;color:var(--phos)}
.proj-h .kind{
  font-size:9.5px;letter-spacing:.12em;text-transform:uppercase;
  color:var(--void);background:var(--phos-dim);padding:.12rem .45rem;
}
.proj p{font-size:13px;color:var(--bone-dim);line-height:1.6}
.proj p b{color:var(--bone);font-weight:400}

/* ── certs ──────────────────────────────────────────────── */
.cert-filter{display:flex;flex-wrap:wrap;gap:.4rem;margin-bottom:1.4rem}
.fbtn{
  background:none;border:1px solid var(--phos-ghost);color:var(--bone-dim);
  font-family:var(--mono);font-size:10.5px;letter-spacing:.1em;
  padding:.35rem .8rem;cursor:pointer;text-transform:uppercase;
  transition:all .15s;
}
.fbtn:hover{border-color:var(--phos-dim);color:var(--phos-dim)}
.fbtn.on{background:var(--phos);border-color:var(--phos);color:var(--void);font-weight:700}

table.certs{width:100%;border-collapse:collapse;font-size:12.5px}
table.certs thead th{
  text-align:left;font-size:9.5px;letter-spacing:.14em;text-transform:uppercase;
  color:var(--bone-dim);font-weight:400;
  padding:.4rem .7rem;border-bottom:1px solid var(--phos-ghost);
}
table.certs td{padding:.55rem .7rem;border-bottom:1px solid rgba(10,61,20,.4);vertical-align:top}
table.certs tbody tr{transition:background .12s}
table.certs tbody tr:hover{background:var(--panel)}
table.certs tbody tr.hide{display:none}
.c-name{color:var(--bone);font-weight:500}
.c-org{color:var(--phos-dim);font-size:11.5px;white-space:nowrap}
.c-date{color:var(--bone-dim);font-size:11px;white-space:nowrap;letter-spacing:.05em}
.c-id{color:var(--phos-ghost);font-size:10px;letter-spacing:.05em}
.st{font-size:9.5px;letter-spacing:.1em;text-transform:uppercase;padding:.1rem .4rem;white-space:nowrap;display:inline-block}
.st.pass{color:var(--phos);border:1px solid var(--phos-dim)}
.st.wip{color:var(--amber);border:1px solid var(--amber)}
.cert-note{margin-top:1rem;font-size:11px;color:var(--bone-dim)}

/* ── skills ─────────────────────────────────────────────── */
.sk-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(210px,1fr));gap:1.6rem}
.sk-col h4{
  font-size:10.5px;letter-spacing:.14em;text-transform:uppercase;
  color:var(--phos);margin-bottom:.7rem;padding-bottom:.4rem;
  border-bottom:1px solid var(--phos-ghost);
}
.sk-col ul{list-style:none}
.sk-col li{font-size:12.5px;color:var(--bone-dim);padding:.16rem 0}
.sk-col li::before{content:'· ';color:var(--phos-ghost)}

/* ── contact ────────────────────────────────────────────── */
#contact .pane-body{padding-top:1.6rem}
.term-out{font-size:13px;line-height:1.9;white-space:pre-wrap;word-break:break-word}
.term-out .k{color:var(--phos-dim);display:inline-block;min-width:11ch}
.term-out .v{color:var(--bone)}
.cursor{
  display:inline-block;width:8px;height:15px;background:var(--phos);
  vertical-align:text-bottom;animation:blink 1.05s step-end infinite;
}
@keyframes blink{0%,49%{opacity:1}50%,100%{opacity:0}}

footer{
  margin-top:4rem;padding-top:1.2rem;
  border-top:1px solid var(--phos-ghost);
  display:flex;flex-wrap:wrap;gap:.6rem 1.5rem;
  font-size:10.5px;letter-spacing:.08em;text-transform:uppercase;
  color:var(--bone-dim);
}
footer .r{margin-left:auto}

@media(max-width:640px){
  .job-h .when{margin-left:0;width:100%}
  #statusbar nav{display:none}
  .term-out .k{min-width:auto;display:block;margin-top:.6rem}
}
</style>
</head>
<body>

<!-- ══════════════════ BOOT ══════════════════ -->
<div id="boot">
  <button id="bootskip">skip ⏎</button>
  <pre id="bootlog"></pre>
</div>

<!-- ══════════════════ SHELL ══════════════════ -->
<div id="shell">

  <div id="statusbar">
    <span class="sb-id">hrach@soc</span>
    <span id="uptime">tier-1 · yerevan</span>
    <nav>
      <a href="#experience">experience</a>
      <a href="#eguard">e-guard</a>
      <a href="#projects">projects</a>
      <a href="#certs">certs</a>
      <a href="#skills">skills</a>
      <a href="#contact">contact</a>
    </nav>
    <span id="clock"></span>
  </div>

  <!-- ── HERO ── -->
  <header id="hero">
    <p class="prompt">$ <b>whoami --verbose</b></p>
    <h1>HRACH<br><span class="surname">SAHAKYAN</span></h1>
    <p class="role">Security Operations Center Analyst — <em>blue team</em>, detection engineering, DFIR. Building the pipelines I get paged by.</p>

    <dl class="hero-meta">
      <div><dt>status</dt><dd class="live">on shift</dd></div>
      <div><dt>current</dt><dd>SoftConstruct</dd></div>
      <div><dt>location</dt><dd>Yerevan, AM</dd></div>
      <div><dt>focus</dt><dd>SIEM · IR · DevSecOps</dd></div>
    </dl>

    <div class="cta-row">
      <a class="cta" href="#experience">./view_experience</a>
      <a class="cta ghost" href="https://github.com/aacc1on" target="_blank" rel="noopener">github</a>
      <a class="cta ghost" href="https://linkedin.com/in/hrach-sahakyan-18a3001b7" target="_blank" rel="noopener">linkedin</a>
      <a class="cta ghost" href="mailto:hsahakyan2003@gmail.com">email</a>
    </div>
  </header>

  <!-- ── EXPERIENCE ── -->
  <section class="pane" id="experience">
    <div class="pane-bar">
      <span class="idx">01</span>
      <span class="cmd">history --work</span>
      <span class="tag">4 roles</span>
    </div>
    <div class="pane-body">
      <h2>Experience</h2>
      <p class="lede">Two years moving from the help desk toward the console — support, then ISMS, then engineering, now live triage.</p>

      <ul class="tl">
        <li class="now">
          <div class="job-h">
            <h3>Security Operations Center Analyst</h3>
            <span class="org">SoftConstruct</span>
            <span class="when now">May 2026 — present</span>
          </div>
          <ul class="bullets">
            <li>Live <b>alert triage and incident response</b> on a rotating D/E/N shift cycle.</li>
            <li>Log analysis and correlation across SIEM sources; escalation and handover documentation.</li>
            <li>Threat hunting against <b>MITRE ATT&amp;CK</b> technique coverage; detection gap notes fed back to engineering.</li>
          </ul>
          <div class="chips"><span class="chip">SIEM</span><span class="chip">Triage</span><span class="chip">IR</span><span class="chip">Threat Hunting</span><span class="chip">ATT&amp;CK</span></div>
        </li>

        <li>
          <div class="job-h">
            <h3>Cyber Security Engineer</h3>
            <span class="org">TUMO Labs</span>
            <span class="when">Feb 2026 — Jul 2026</span>
          </div>
          <ul class="bullets">
            <li>DevSecOps engineer on <b>E-Guard</b>, a GRC platform built as an NSDE startup at TUMO Labs.</li>
            <li>Owned CI/CD, production infrastructure, the SIEM stack, and the offensive testing of the platform itself. <a href="#eguard">Full breakdown ↓</a></li>
          </ul>
          <div class="chips"><span class="chip">DevSecOps</span><span class="chip">GRC</span><span class="chip">Docker</span><span class="chip">Grafana</span><span class="chip">Pentest</span></div>
        </li>

        <li>
          <div class="job-h">
            <h3>IT Security Intern — ISMS</h3>
            <span class="org">Ucom</span>
            <span class="when">Jan 2026 — Apr 2026</span>
          </div>
          <ul class="bullets">
            <li>Information Security Management System department — security controls, policy, and audit-side work at a national telecom operator.</li>
            <li>Practical exposure to <b>ISO 27001-aligned</b> processes inside a large production environment.</li>
          </ul>
          <div class="chips"><span class="chip">ISMS</span><span class="chip">ISO 27001</span><span class="chip">Audit</span><span class="chip">Policy</span></div>
        </li>

        <li>
          <div class="job-h">
            <h3>Student Trainee</h3>
            <span class="org">Picsart Academy</span>
            <span class="when">Nov 2024 — Mar 2026</span>
          </div>
          <ul class="bullets">
            <li>Long-form technical foundation: <b>Linux, Kali, networking, offensive tooling</b>, and the sysadmin work everything else sits on.</li>
            <li>Capped by <b>DevHack</b> — Picsart Academy's security program, Mar 2026.</li>
          </ul>
          <div class="chips"><span class="chip">Linux</span><span class="chip">Kali</span><span class="chip">Networking</span><span class="chip">Sysadmin</span></div>
        </li>
      </ul>
    </div>
  </section>

  <!-- ── E-GUARD DEEP DIVE ── -->
  <section class="pane" id="eguard">
    <div class="pane-bar">
      <span class="idx">02</span>
      <span class="cmd">cat e-guard/postmortem.md</span>
      <span class="tag">6 months · full stack</span>
    </div>
    <div class="pane-body">
      <h2>E-Guard <span style="color:var(--bone-dim);font-weight:400;font-size:.6em">// develop.e-guard.ai</span></h2>
      <p class="lede">A Governance, Risk &amp; Compliance platform — NSDE startup out of TUMO Labs. I came in as DevOps and left having also run the SIEM, the pentest, and the incident cleanup. Below is what I actually owned.</p>

      <div class="eg-grid">
        <div class="eg-cell">
          <h4>Platform &amp; Delivery</h4>
          <p>Shipped and ran the stack: <b>FastAPI</b> backend, <b>Next.js</b> frontend, <b>PostgreSQL</b>, all containerised with Docker Compose on a Contabo VPS. Fixed the compose and <b>Alembic</b> migration failures that were blocking deploys.</p>
        </div>
        <div class="eg-cell">
          <h4>CI/CD</h4>
          <p>Built the <b>GitHub Actions</b> pipelines — automated build, test, and SSH-based deploy to production. Turned a manual release into a push.</p>
        </div>
        <div class="eg-cell">
          <h4>Edge &amp; TLS</h4>
          <p><b>Nginx</b> reverse proxy fronted by <b>Cloudflare</b> SSL. Earlier iteration ran on DuckDNS + Let's Encrypt before the domain moved.</p>
        </div>
        <div class="eg-cell">
          <h4>SIEM / Mini SOC</h4>
          <p>Stood up the full monitoring stack in production: <b>CrowdSec</b> for behavioural blocking, <b>Loki + Promtail</b> for log aggregation, <b>Grafana</b> with custom dashboards. The company got visibility it did not previously have.</p>
        </div>
        <div class="eg-cell">
          <h4>Incident &amp; Hardening</h4>
          <p>Identified evidence of a <b>prior SSH breach</b> on the server, then hardened it — key-only auth, surface reduction, and the detection to catch a repeat.</p>
        </div>
        <div class="eg-cell">
          <h4>Offensive Testing</h4>
          <p>Ran a <b>penetration test against E-Guard itself</b> and reported the findings. Built a full <b>Postman</b> collection for API testing while I was in there.</p>
        </div>
        <div class="eg-cell">
          <h4>AiTM Phishing Defence</h4>
          <p>Designed the anti-phishing posture: <b>FIDO2</b> enforcement, an anti-AiTM beacon, and lookalike-domain monitoring via <b>Certificate Transparency logs + dnstwist</b>.</p>
        </div>
        <div class="eg-cell">
          <h4>Workspace Isolation</h4>
          <p>Built an on-device isolation design for a <b>5,000+ seat Google Workspace</b> tenant on a zero budget — <b>Windows Sandbox</b> and <b>Chrome Enterprise Core</b> instead of a licence spend.</p>
        </div>
        <div class="eg-cell">
          <h4>Threat Intel / BGP</h4>
          <p>Analysed <b>BGP and routing risk</b> arising from a Telecom Armenia–AzerTelecom transit agreement, and wrote passive monitoring scripts to watch for path anomalies.</p>
        </div>
      </div>
    </div>
  </section>

  <!-- ── PROJECTS ── -->
  <section class="pane" id="projects">
    <div class="pane-bar">
      <span class="idx">03</span>
      <span class="cmd">ls -la ~/lab</span>
      <span class="tag">personal work</span>
    </div>
    <div class="pane-body">
      <h2>Lab &amp; Projects</h2>
      <p class="lede">The things I build when nobody's paying me to. Mostly detection, mostly broken on purpose.</p>

      <div class="proj">
        <div class="proj-h"><h3>Mini SOC Home Lab</h3><span class="kind">ongoing</span></div>
        <p>A full detection environment on my own hardware. <b>Wazuh</b> for endpoint telemetry, <b>Suricata</b> for network IDS, <b>DVWA</b> and <b>Juice Shop</b> as the things I attack to generate the alerts. Currently building out an <b>OPNsense</b> NGFW as the perimeter. Windows AD domain environments in VirtualBox for the identity side.</p>
      </div>

      <div class="proj">
        <div class="proj-h"><h3>Security Scoring Platform</h3><span class="kind">build</span></div>
        <p>An automated posture-scoring system fusing <b>Wazuh</b> agent data, <b>Loki</b> logs, and <b>Grafana</b> visualisation, with an AI layer summarising findings into a single score.</p>
      </div>

      <div class="proj">
        <div class="proj-h"><h3>SNS CTF — DFIR Track</h3><span class="kind">competition</span></div>
        <p>Solved <b>PHP obfuscation</b> and <b>DNS tunnelling</b> challenges, then wrote them up as professional DFIR reports rather than flag dumps. Report-writing is half the job.</p>
      </div>

      <div class="proj">
        <div class="proj-h"><h3>ADCS Attack Path Research</h3><span class="kind">research</span></div>
        <p>Deep dive into <b>Active Directory Certificate Services</b> misconfiguration classes <b>ESC1 through ESC14</b>, with hands-on <b>Certipy</b> assessment against a lab domain.</p>
      </div>

      <div class="proj">
        <div class="proj-h"><h3>WannaCry Forensics</h3><span class="kind">dfir</span></div>
        <p>Disk-image analysis of a <b>WannaCry</b> infection using <b>Autopsy</b> — artefact recovery, timeline reconstruction, and an incident report.</p>
      </div>

      <div class="proj">
        <div class="proj-h"><h3>SOC Shift Dashboard</h3><span class="kind">tooling</span></div>
        <p>A shift-rotation scheduler for SOC teams — <b>Node.js / Express / EJS</b>, admin panel, built because the spreadsheet was not surviving a D/E/N rotation.</p>
      </div>

      <div class="proj">
        <div class="proj-h"><h3>Certification Mock Exam Engine</h3><span class="kind">tooling</span></div>
        <p>Interactive practice-exam tools for <b>ISC2 CC</b> and <b>CompTIA Security+ (SY0-701)</b>. Built to study, kept because they worked.</p>
      </div>
    </div>
  </section>

  <!-- ── CERTIFICATIONS ── -->
  <section class="pane" id="certs">
    <div class="pane-bar">
      <span class="idx">04</span>
      <span class="cmd">certs --list --sort=date</span>
      <span class="tag" id="certcount">20 records</span>
    </div>
    <div class="pane-body">
      <h2>Certifications</h2>
      <p class="lede">Blue-team path, taken in order. ISC2 CC → Security+ → BTL1 / PNPT is the road; CSOA is the next milestone.</p>

      <div class="cert-filter">
        <button class="fbtn on" data-f="all">all</button>
        <button class="fbtn" data-f="ISC2">ISC2</button>
        <button class="fbtn" data-f="Cisco">Cisco</button>
        <button class="fbtn" data-f="Fortinet">Fortinet</button>
        <button class="fbtn" data-f="LetsDefend">LetsDefend</button>
        <button class="fbtn" data-f="TryHackMe">TryHackMe</button>
        <button class="fbtn" data-f="Hackviser">Hackviser</button>
      </div>

      <table class="certs">
        <thead>
          <tr><th>Credential</th><th>Issuer</th><th>Date</th><th>Status</th></tr>
        </thead>
        <tbody id="certbody">
          <tr data-o="Hackviser"><td><span class="c-name">CSOA — Certified SOC Analyst</span><br><span class="c-id">SIEM · IR · log analysis · threat hunting · malware analysis</span></td><td class="c-org">Hackviser</td><td class="c-date">next target</td><td><span class="st wip">in progress</span></td></tr>
          <tr data-o="Hackviser"><td><span class="c-name">Certified Cybersecurity Foundations</span><br><span class="c-id">HV-CORE-EDOA9CCG</span></td><td class="c-org">Hackviser</td><td class="c-date">Jul 2026</td><td><span class="st pass">earned</span></td></tr>
          <tr data-o="Fortinet"><td><span class="c-name">FortiGate 7.6 Operator</span><br><span class="c-id">NSE 3</span></td><td class="c-org">Fortinet</td><td class="c-date">Jul 2026</td><td><span class="st pass">earned</span></td></tr>
          <tr data-o="LetsDefend"><td><span class="c-name">SOC Analyst Learning Path</span></td><td class="c-org">LetsDefend</td><td class="c-date">May 2026</td><td><span class="st pass">earned</span></td></tr>
          <tr data-o="ISC2"><td><span class="c-name">CC D5 — Security Operations</span></td><td class="c-org">ISC2</td><td class="c-date">May 2026</td><td><span class="st pass">earned</span></td></tr>
          <tr data-o="ISC2"><td><span class="c-name">CC D4 — Network Security</span></td><td class="c-org">ISC2</td><td class="c-date">Apr 2026</td><td><span class="st pass">earned</span></td></tr>
          <tr data-o="ISC2"><td><span class="c-name">CC D3 — Access Control Concepts</span></td><td class="c-org">ISC2</td><td class="c-date">Apr 2026</td><td><span class="st pass">earned</span></td></tr>
          <tr data-o="ISC2"><td><span class="c-name">CC D2 — Incident Response, BC &amp; DR</span></td><td class="c-org">ISC2</td><td class="c-date">Apr 2026</td><td><span class="st pass">earned</span></td></tr>
          <tr data-o="ISC2"><td><span class="c-name">CC D1 — Security Principles</span></td><td class="c-org">ISC2</td><td class="c-date">Apr 2026</td><td><span class="st pass">earned</span></td></tr>
          <tr data-o="ManageEngine"><td><span class="c-name">ADAudit Plus Starter Kit</span></td><td class="c-org">ManageEngine</td><td class="c-date">Apr 2026</td><td><span class="st pass">earned</span></td></tr>
          <tr data-o="UFAR"><td><span class="c-name">Cybersecurity Advanced Training</span></td><td class="c-org">UFAR</td><td class="c-date">Apr 2026</td><td><span class="st pass">earned</span></td></tr>
          <tr data-o="Cisco"><td><span class="c-name">Junior Cybersecurity Analyst — Career Path</span></td><td class="c-org">Cisco</td><td class="c-date">Apr 2026</td><td><span class="st pass">earned</span></td></tr>
          <tr data-o="Cisco"><td><span class="c-name">Endpoint Security</span></td><td class="c-org">Cisco</td><td class="c-date">Apr 2026</td><td><span class="st pass">earned</span></td></tr>
          <tr data-o="Cisco"><td><span class="c-name">Networking Devices &amp; Initial Configuration</span></td><td class="c-org">Cisco</td><td class="c-date">Apr 2026</td><td><span class="st pass">earned</span></td></tr>
          <tr data-o="Picsart"><td><span class="c-name">DevHack</span></td><td class="c-org">Picsart Academy</td><td class="c-date">Mar 2026</td><td><span class="st pass">earned</span></td></tr>
          <tr data-o="Cisco"><td><span class="c-name">Ethical Hacker</span></td><td class="c-org">Cisco</td><td class="c-date">Feb 2026</td><td><span class="st pass">earned</span></td></tr>
          <tr data-o="Cisco"><td><span class="c-name">Networking Basics</span></td><td class="c-org">Cisco</td><td class="c-date">Feb 2026</td><td><span class="st pass">earned</span></td></tr>
          <tr data-o="Cisco"><td><span class="c-name">Introduction to Cybersecurity</span></td><td class="c-org">Cisco</td><td class="c-date">Feb 2026</td><td><span class="st pass">earned</span></td></tr>
          <tr data-o="Cisco"><td><span class="c-name">Linux Unhatched</span></td><td class="c-org">Cisco</td><td class="c-date">Feb 2026</td><td><span class="st pass">earned</span></td></tr>
          <tr data-o="TryHackMe"><td><span class="c-name">Pre Security</span><br><span class="c-id">THM-ZXHCNDZWBP</span></td><td class="c-org">TryHackMe</td><td class="c-date">Nov 2025</td><td><span class="st pass">earned</span></td></tr>
          <tr data-o="GreatLearning"><td><span class="c-name">Introduction to DevOps</span></td><td class="c-org">Great Learning</td><td class="c-date">Aug 2025</td><td><span class="st pass">earned</span></td></tr>
        </tbody>
      </table>
      <p class="cert-note">Credential IDs shown where issued. Full verification links available on request or via LinkedIn.</p>
    </div>
  </section>

  <!-- ── SKILLS ── -->
  <section class="pane" id="skills">
    <div class="pane-bar">
      <span class="idx">05</span>
      <span class="cmd">skills --group-by=domain</span>
      <span class="tag">stack</span>
    </div>
    <div class="pane-body">
      <h2>Stack</h2>
      <p class="lede">What I actually run, not what I have read about.</p>

      <div class="sk-grid">
        <div class="sk-col">
          <h4>Detection &amp; Response</h4>
          <ul>
            <li>Wazuh</li><li>Suricata</li><li>Loki / Promtail</li>
            <li>Grafana</li><li>CrowdSec</li><li>Splunk (BOTS datasets)</li>
            <li>MITRE ATT&amp;CK</li><li>Autopsy</li><li>TheHive</li>
          </ul>
        </div>
        <div class="sk-col">
          <h4>Infrastructure</h4>
          <ul>
            <li>Linux (Debian, Ubuntu, Kali)</li><li>Windows Server</li>
            <li>Docker / Compose</li><li>Kubernetes / k3s</li>
            <li>Ansible</li><li>Nginx</li><li>PostgreSQL</li><li>Terraform</li>
          </ul>
        </div>
        <div class="sk-col">
          <h4>Identity &amp; Network</h4>
          <ul>
            <li>Active Directory</li><li>ADCS (ESC1–ESC14)</li>
            <li>Certipy</li><li>OPNsense</li><li>FortiGate</li>
            <li>Cisco IOS</li><li>VLANs / routing</li><li>BGP fundamentals</li>
          </ul>
        </div>
        <div class="sk-col">
          <h4>Engineering</h4>
          <ul>
            <li>Python</li><li>Bash</li><li>Node.js / Express</li>
            <li>FastAPI</li><li>Git / GitHub Actions</li>
            <li>Postman</li><li>n8n</li>
          </ul>
        </div>
        <div class="sk-col">
          <h4>Offensive</h4>
          <ul>
            <li>Web app pentesting</li><li>Burp Suite</li>
            <li>Nmap</li><li>OSCP methodology</li>
            <li>CTF / DFIR reporting</li>
          </ul>
        </div>
        <div class="sk-col">
          <h4>Languages</h4>
          <ul>
            <li>Armenian — native</li><li>English — professional</li>
            <li>Russian — fluent</li><li>French — UFAR</li>
          </ul>
        </div>
      </div>
    </div>
  </section>

  <!-- ── CONTACT ── -->
  <section class="pane" id="contact">
    <div class="pane-bar">
      <span class="idx">06</span>
      <span class="cmd">contact --open</span>
      <span class="tag">open to work</span>
    </div>
    <div class="pane-body">
      <h2>Get in touch</h2>
      <p class="lede">Open to SOC, detection engineering, and DevSecOps conversations. Yerevan-based, remote-friendly.</p>

      <div class="term-out"><span class="k">email</span> <span class="v"><a href="mailto:hsahakyan2003@gmail.com">hsahakyan2003@gmail.com</a></span>
<span class="k">phone</span> <span class="v"><a href="tel:+37433636379">+374 33 636379</a> · <a href="tel:+37433106715">+374 33 106715</a></span>
<span class="k">github</span> <span class="v"><a href="https://github.com/aacc1on" target="_blank" rel="noopener">github.com/aacc1on</a></span>
<span class="k">linkedin</span> <span class="v"><a href="https://linkedin.com/in/hrach-sahakyan-18a3001b7" target="_blank" rel="noopener">/in/hrach-sahakyan-18a3001b7</a></span>
<span class="k">location</span> <span class="v">Yerevan, Armenia · UTC+4</span>
<span class="k">education</span> <span class="v">Université française en Arménie (UFAR) — Cybersecurity</span>

<span class="k">$</span> <span class="cursor"></span></div>
    </div>
  </section>

  <footer>
    <span>hrach sahakyan</span>
    <span>· soc analyst</span>
    <span>· yerevan</span>
    <span class="r">built from scratch — no framework, no tracker</span>
  </footer>

</div>

<script>
(function(){
  'use strict';

  /* ── BOOT SEQUENCE ─────────────────────────────────── */
  const LINES = [
    ['dim','SOC-CONSOLE v4.1  ·  node: hrach@soc  ·  Yerevan / UTC+4'],
    ['dim','────────────────────────────────────────────────────────'],
    ['',   'init  · mounting /dev/experience ............... ','ok','[ OK ]'],
    ['',   'init  · loading detection ruleset .............. ','ok','[ OK ]'],
    ['',   'init  · attaching log pipeline (loki) ......... ','ok','[ OK ]'],
    ['',   'init  · starting suricata IDS ................. ','ok','[ OK ]'],
    ['',   'init  · syncing threat intel feeds ............ ','ok','[ OK ]'],
    ['',   'auth  · verifying credentials [21 records] .... ','ok','[ OK ]'],
    ['',   'auth  · CSOA certification .................... ','wrn','[ WIP ]'],
    ['',   'net   · monitoring BGP paths ................. ','ok','[ OK ]'],
    ['',   'shift · rotation D/E/N ....................... ','ok','[ ACTIVE ]'],
    ['dim','────────────────────────────────────────────────────────'],
    ['ttl','operator authenticated. dropping to shell.'],
    ['ok', '$ _'],
  ];

  const bootEl  = document.getElementById('boot');
  const logEl   = document.getElementById('bootlog');
  const skipBtn = document.getElementById('bootskip');
  const shell   = document.getElementById('shell');
  const reduced = window.matchMedia('(prefers-reduced-motion: reduce)').matches;
  let finished  = false;

  function finish(){
    if(finished) return;
    finished = true;
    bootEl.classList.add('done');
    shell.classList.add('live');
    document.body.style.overflow = '';
    setTimeout(()=>bootEl.remove(), 1400);
  }

  function esc(s){ return s.replace(/&/g,'&amp;').replace(/</g,'&lt;'); }

  function run(){
    document.body.style.overflow = 'hidden';
    let i = 0;
    (function next(){
      if(i >= LINES.length){ setTimeout(finish, 480); return; }
      const [cls, text, sCls, sTxt] = LINES[i];
      const span = document.createElement('span');
      if(cls) span.className = cls;
      span.innerHTML = esc(text) + (sTxt ? '<span class="'+sCls+'">'+esc(sTxt)+'</span>' : '');
      logEl.appendChild(span);
      logEl.appendChild(document.createTextNode('\n'));
      i++;
      setTimeout(next, 55 + Math.random()*95);
    })();
  }

  skipBtn.addEventListener('click', finish);
  document.addEventListener('keydown', e => {
    if(!finished && (e.key === 'Enter' || e.key === 'Escape' || e.key === ' ')) finish();
  });

  if(reduced || sessionStorage.getItem('booted')){
    finish();
  } else {
    sessionStorage.setItem('booted','1');
    run();
  }

  /* ── CLOCK ─────────────────────────────────────────── */
  const clk = document.getElementById('clock');
  function tick(){
    const d = new Date();
    const p = n => String(n).padStart(2,'0');
    clk.textContent = p(d.getHours())+':'+p(d.getMinutes())+':'+p(d.getSeconds());
  }
  tick(); setInterval(tick, 1000);

  /* ── PANE REVEAL ───────────────────────────────────── */
  const panes = document.querySelectorAll('section.pane');
  if('IntersectionObserver' in window && !reduced){
    const io = new IntersectionObserver(es => {
      es.forEach(e => { if(e.isIntersecting){ e.target.classList.add('seen'); io.unobserve(e.target); }});
    }, {threshold:.12, rootMargin:'0px 0px -40px 0px'});
    panes.forEach(p => io.observe(p));
  } else {
    panes.forEach(p => p.classList.add('seen'));
  }

  /* ── NAV HIGHLIGHT ─────────────────────────────────── */
  const links = document.querySelectorAll('#statusbar nav a');
  if('IntersectionObserver' in window){
    const nio = new IntersectionObserver(es => {
      es.forEach(e => {
        if(e.isIntersecting){
          links.forEach(a => a.classList.toggle('on', a.getAttribute('href') === '#'+e.target.id));
        }
      });
    }, {threshold:.25, rootMargin:'-20% 0px -55% 0px'});
    panes.forEach(p => nio.observe(p));
  }

  /* ── CERT FILTER ───────────────────────────────────── */
  const rows  = [...document.querySelectorAll('#certbody tr')];
  const count = document.getElementById('certcount');
  document.querySelectorAll('.fbtn').forEach(btn => {
    btn.addEventListener('click', () => {
      const f = btn.dataset.f;
      document.querySelectorAll('.fbtn').forEach(b => b.classList.toggle('on', b === btn));
      let n = 0;
      rows.forEach(r => {
        const show = (f === 'all' || r.dataset.o === f);
        r.classList.toggle('hide', !show);
        if(show) n++;
      });
      count.textContent = n + (n === 1 ? ' record' : ' records');
    });
  });

  /* ── KONAMI-LITE: type "sudo" ──────────────────────── */
  let buf = '';
  document.addEventListener('keydown', e => {
    if(e.key.length !== 1) return;
    buf = (buf + e.key.toLowerCase()).slice(-4);
    if(buf === 'sudo'){
      document.documentElement.style.setProperty('--phos','#FFB000');
      document.documentElement.style.setProperty('--phos-dim','#B37B00');
      document.documentElement.style.setProperty('--phos-ghost','#3D2A00');
      setTimeout(()=>{
        document.documentElement.style.setProperty('--phos','#00F72D');
        document.documentElement.style.setProperty('--phos-dim','#0A8F1E');
        document.documentElement.style.setProperty('--phos-ghost','#0A3D14');
      }, 4000);
      buf = '';
    }
  });
})();
</script>
</body>
</html>
