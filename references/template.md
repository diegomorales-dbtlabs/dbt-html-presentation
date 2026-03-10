# HTML Template Reference

This is the complete base HTML file. Copy it, then replace the example slides with real content.
Every CSS class and slide type you need is defined here.

---

## Full Template

```html
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>PRESENTATION TITLE</title>
<style>
/* ── Reset ───────────────────────────────────────────── */
*, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }
html, body { width:100%; height:100%; background:#111; font-family:Arial,system-ui,sans-serif; overflow:hidden; }

/* ── Design tokens ────────────────────────────────────── */
:root {
  --orange:      #FE6703;
  --purple:      #632FF5;
  --blue:        #1894F8;
  --yellow:      #FFCC25;
  --red:         #E53935;
  --dark:        #1A1A1A;
  --gray:        #595959;
  --light-gray:  #EEEEEE;
  --code-bg:     #0D1117;
  --code-fg:     #E2E8F0;
  --code-green:  #7EE787;
  --code-orange: #FFA657;
  --code-dim:    #8B949E;
  --code-blue:   #79C0FF;
  --code-str:    #A5D6FF;
}

/* ── Slide engine ─────────────────────────────────────── */
.deck { position:relative; width:100%; height:100%; display:flex; align-items:center; justify-content:center; }
.slide {
  position:absolute; width:1280px; height:720px;
  background:#fff; display:none; flex-direction:column;
  overflow:hidden; box-shadow:0 8px 60px rgba(0,0,0,.5);
}
.slide.active { display:flex; }

/* ── Breadcrumb ───────────────────────────────────────── */
.slide-section-label {
  position:absolute; top:16px; left:64px;
  font-size:10px; font-weight:700; letter-spacing:.1em;
  text-transform:uppercase; color:var(--orange);
}

/* ── Footer ───────────────────────────────────────────── */
.slide-footer {
  position:absolute; bottom:0; left:0; right:0; height:44px;
  display:flex; align-items:center; padding:0 56px;
  border-top:1px solid var(--light-gray);
}
.footer-logo { font-size:13px; font-weight:700; color:var(--orange); letter-spacing:.05em; }
.slide-number { margin-left:auto; font-size:12px; color:var(--gray); }

/* ── Shared header ────────────────────────────────────── */
.slide-h { font-size:38px; font-weight:700; color:var(--dark); line-height:1.15; letter-spacing:-.01em; margin-bottom:6px; }
.slide-sub { font-size:15px; color:var(--gray); line-height:1.5; margin-bottom:4px; }

/* ── Body text ────────────────────────────────────────── */
.body-text { font-size:15px; color:var(--dark); line-height:1.65; }
ul.bullets { list-style:none; display:flex; flex-direction:column; gap:10px; margin-top:8px; }
ul.bullets li { display:flex; gap:10px; align-items:flex-start; font-size:15px; color:var(--dark); line-height:1.5; }
ul.bullets li::before { content:'●'; color:var(--orange); font-size:10px; flex-shrink:0; margin-top:4px; }
strong { font-weight:700; }
em { color:var(--orange); font-style:normal; font-weight:600; }
code { font-family:'IBM Plex Mono','Courier New',monospace; font-size:.88em; background:rgba(99,47,245,.1); color:var(--purple); border-radius:3px; padding:1px 5px; }

/* ── Code panel ───────────────────────────────────────── */
.code-panel {
  background:var(--code-bg); border:2px solid var(--orange);
  border-radius:8px; padding:18px 20px; flex:1; overflow:auto; display:flex; flex-direction:column;
}
.code-panel.border-red   { border-color:#953939; }
.code-panel.border-green { border-color:#2ea043; }
pre.code-block {
  font-family:'IBM Plex Mono','Courier New',monospace; font-size:12.5px;
  line-height:1.65; color:var(--code-fg); white-space:pre; tab-size:2;
}
/* Syntax classes */
.kw { color:var(--code-green);  }   /* SQL/YAML/Jinja keywords, dbt config keys */
.ji { color:var(--code-orange); }   /* Jinja {{ }}, ref(), source(), macro calls, file paths */
.cm { color:var(--code-dim);    }   /* Comments -- # */
.st { color:var(--code-str);    }   /* String literals */
.nu { color:var(--code-blue);   }   /* Numbers, booleans */
.hi { color:var(--yellow); font-weight:700; }  /* Highlighted / important token */

/* ── SLIDE TYPE: Title ───────────────────────────────── */
.slide-title { background:#fff; align-items:flex-start; justify-content:center; padding:72px 80px; }
.slide-title .eyebrow { font-size:12px; font-weight:700; letter-spacing:.12em; text-transform:uppercase; color:var(--orange); margin-bottom:28px; }
.slide-title h1 { font-size:54px; font-weight:700; line-height:1.1; color:var(--dark); max-width:800px; margin-bottom:24px; }
.slide-title .subtitle { font-size:20px; color:var(--gray); max-width:700px; line-height:1.5; }
.slide-title .title-bar { position:absolute; top:0; left:0; width:8px; height:100%; background:var(--orange); }
.slide-title .slide-footer { border-top-color:var(--light-gray); }

/* ── SLIDE TYPE: Section Divider ─────────────────────── */
.slide-divider {
  background:radial-gradient(ellipse at 38% 50%, #5BBEFF 0%, #1F81EC 15%, #5B3DEA 45%, #7331F7 70%, #900CEC 100%);
  align-items:center; justify-content:center; position:relative;
}
.slide-divider::after {
  content:''; position:absolute; inset:0; pointer-events:none; z-index:1;
  background-image:url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='300' height='300'%3E%3Cfilter id='n'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.75' numOctaves='4' stitchTiles='stitch'/%3E%3CfeColorMatrix type='saturate' values='0'/%3E%3C/filter%3E%3Crect width='300' height='300' filter='url(%23n)' opacity='0.08'/%3E%3C/svg%3E");
}
.slide-divider h2 { position:relative; z-index:2; font-size:58px; font-weight:700; color:#fff; text-align:center; letter-spacing:-.01em; }
.slide-divider .slide-footer { border-top-color:rgba(255,255,255,.2); }
.slide-divider .footer-logo { color:rgba(255,255,255,.7); }
.slide-divider .slide-number { color:rgba(255,255,255,.5); }

/* ── SLIDE TYPE: Content (prose only) ────────────────── */
.slide-content { padding:52px 64px 52px; justify-content:flex-start; }

/* ── SLIDE TYPE: Content + Code ──────────────────────── */
.slide-content-code { padding:0; flex-direction:column; }
.slide-content-code > .s-head { padding:36px 56px 0; flex-shrink:0; }
.slide-content-code > .two-col { flex:1; display:flex; padding:20px 56px 48px; gap:36px; min-height:0; }
.two-col .body-col { flex:0 0 44%; display:flex; flex-direction:column; gap:14px; overflow:hidden; }
.two-col .code-col { flex:1; display:flex; flex-direction:column; }

/* ── SLIDE TYPE: Before / After ──────────────────────── */
.slide-before-after { padding:0; flex-direction:column; }
.slide-before-after > .s-head { padding:36px 56px 0; flex-shrink:0; }
.before-after-cols { flex:1; display:flex; padding:16px 56px 48px; gap:24px; min-height:0; }
.before-col, .after-col { flex:1; display:flex; flex-direction:column; gap:10px; }
.col-label { font-size:11px; font-weight:700; letter-spacing:.1em; text-transform:uppercase; padding:6px 12px; border-radius:5px; display:inline-block; margin-bottom:2px; }
.before-col .col-label { background:rgba(149,57,57,.12); color:#953939; }
.after-col  .col-label { background:rgba(99,47,245,.1);   color:var(--purple); }
.before-col .code-panel { border-color:#953939; }
.after-col  .code-panel { border-color:var(--orange); }
/* Optionally use prose instead of code in before/after columns */
.col-prose { display:flex; flex-direction:column; gap:10px; padding:14px 16px; background:#FAFAFA; border-radius:8px; border:1.5px solid var(--light-gray); flex:1; overflow:auto; }
.before-col .col-prose { border-color:#D9A0A0; }
.after-col  .col-prose { border-color:rgba(99,47,245,.3); }

/* ── SLIDE TYPE: Architecture Diagram ────────────────── */
.slide-arch { padding:44px 64px 52px; flex-direction:column; }

/* Pipeline flow (horizontal boxes + arrows) */
.arch-pipeline { display:flex; align-items:center; justify-content:center; gap:4px; margin:28px 0; flex-wrap:nowrap; }
.arch-box {
  background:var(--light-gray); border:2px solid #CCC; border-radius:10px;
  padding:14px 16px; text-align:center; min-width:110px; flex:1; max-width:180px;
}
.arch-box .ab-title { font-size:14px; font-weight:700; color:var(--dark); }
.arch-box .ab-sub   { font-size:11px; color:var(--gray); margin-top:3px; font-family:'IBM Plex Mono','Courier New',monospace; }
.arch-box.ab-source   { background:rgba(25,148,248,.1);  border-color:var(--blue);   }
.arch-box.ab-stage    { background:rgba(254,103,3,.1);   border-color:var(--orange); }
.arch-box.ab-int      { background:rgba(99,47,245,.1);   border-color:var(--purple); }
.arch-box.ab-mart     { background:rgba(99,47,245,.18);  border-color:var(--purple); }
.arch-box.ab-output   { background:rgba(255,204,37,.15); border-color:var(--yellow); }
.arch-box.ab-dbt      { background:rgba(254,103,3,.15);  border-color:var(--orange); }
.arch-arrow { font-size:20px; color:#AAA; padding:0 2px; flex-shrink:0; }

/* Layered component grid */
.arch-layers { display:flex; flex-direction:column; gap:10px; margin-top:20px; flex:1; }
.arch-layer { display:flex; gap:10px; align-items:stretch; }
.arch-layer-label {
  width:80px; flex-shrink:0; font-size:10px; font-weight:700;
  text-transform:uppercase; letter-spacing:.08em; color:var(--gray);
  display:flex; align-items:center; padding-right:8px;
  border-right:2px solid var(--light-gray);
}
.arch-component {
  flex:1; background:#FAFAFA; border-radius:8px; padding:10px 14px;
  border-left:4px solid transparent; min-width:0;
}
.arch-component .ac-name { font-size:13px; font-weight:700; color:var(--dark); }
.arch-component .ac-desc { font-size:12px; color:var(--gray); margin-top:3px; line-height:1.4; }
.arch-component.ac-orange { border-left-color:var(--orange); background:rgba(254,103,3,.05); }
.arch-component.ac-purple { border-left-color:var(--purple); background:rgba(99,47,245,.05); }
.arch-component.ac-blue   { border-left-color:var(--blue);   background:rgba(25,148,248,.05); }
.arch-component.ac-gray   { border-left-color:#AAA; }

/* ── SLIDE TYPE: Numbered Steps / Recommendations ─────── */
.slide-numbered { padding:48px 64px; flex-direction:column; }
.numbered-items { display:flex; flex-direction:column; gap:24px; margin-top:28px; }
.numbered-item { display:flex; gap:18px; align-items:flex-start; }
.num-badge {
  flex-shrink:0; width:34px; height:34px; background:var(--purple);
  color:#fff; border-radius:7px; display:flex; align-items:center; justify-content:center;
  font-size:15px; font-weight:700; margin-top:2px;
}
.item-title { font-size:17px; font-weight:700; color:var(--dark); margin-bottom:3px; }
.item-desc  { font-size:14px; color:var(--gray); line-height:1.5; }

/* ── SLIDE TYPE: Three-column ─────────────────────────── */
.slide-3col { padding:48px 64px; flex-direction:column; }
.three-col { display:flex; flex:1; gap:0; margin-top:28px; }
.col-item { flex:1; padding:0 36px; border-left:1px solid var(--light-gray); display:flex; flex-direction:column; gap:10px; }
.col-item:first-child { border-left:none; padding-left:0; }
.col-icon { font-size:28px; margin-bottom:6px; }
.col-head { font-size:19px; font-weight:700; color:var(--dark); }
.col-body { font-size:14px; color:var(--gray); line-height:1.6; }
.col-body code { font-size:.85em; }

/* ── SLIDE TYPE: Full-slide code ──────────────────────── */
.slide-code-full { padding:0; flex-direction:column; }
.slide-code-full > .s-head { padding:32px 56px 0; flex-shrink:0; }
.slide-code-full > .full-code-wrap { flex:1; padding:16px 56px 48px; min-height:0; display:flex; flex-direction:column; }
.slide-code-full .code-panel { font-size:12px; }

/* ── SLIDE TYPE: Media ───────────────────────────────── */
.slide-media { padding:0; flex-direction:column; }
.slide-media > .s-head { padding:36px 56px 0; flex-shrink:0; }
.slide-media > .media-wrap { flex:1; display:flex; gap:28px; padding:18px 56px 48px; min-height:0; }
.media-stage {
  flex:1.15; min-width:0; display:flex; align-items:center; justify-content:center;
  background:#F7F7F9; border:1.5px solid var(--light-gray); border-radius:10px; overflow:hidden;
}
.media-stage img {
  width:100%; height:100%; object-fit:contain; display:block; background:#fff;
}
.media-notes {
  flex:0 0 30%; min-width:280px; display:flex; flex-direction:column; gap:14px;
}
.media-caption {
  font-size:12px; line-height:1.5; color:var(--gray); padding:10px 12px;
  background:#FAFAFA; border-radius:8px; border:1px solid var(--light-gray);
}

/* ── SLIDE TYPE: Media + Code ────────────────────────── */
.slide-media-code { padding:0; flex-direction:column; }
.slide-media-code > .s-head { padding:36px 56px 0; flex-shrink:0; }
.slide-media-code > .media-code-wrap {
  flex:1; display:grid; grid-template-columns:1.05fr .95fr; gap:28px;
  padding:18px 56px 48px; min-height:0;
}
.media-code-visual {
  min-width:0; display:flex; flex-direction:column; gap:12px;
}
.media-code-visual .media-stage {
  min-height:0; flex:1;
}
.media-code-code {
  min-width:0; display:flex; flex-direction:column;
}

/* ── Navigation overlay ───────────────────────────────── */
#nav {
  position:fixed; bottom:20px; left:50%; transform:translateX(-50%);
  display:flex; align-items:center; gap:10px;
  background:rgba(0,0,0,.72); backdrop-filter:blur(8px);
  border-radius:40px; padding:7px 18px; z-index:100;
  opacity:0; transition:opacity .2s;
}
body:hover #nav { opacity:1; }
#nav button { background:none; border:none; cursor:pointer; color:#fff; font-size:22px; line-height:1; padding:0 4px; opacity:.85; }
#nav button:hover { opacity:1; }
#nav button:disabled { opacity:.3; cursor:default; }
#counter { font-size:13px; color:rgba(255,255,255,.7); min-width:52px; text-align:center; }
</style>
</head>
<body>
<div class="deck" id="deck">


<!-- ═══ SLIDE — Title ══════════════════════════════════ -->
<section class="slide slide-title active">
  <div class="title-bar"></div>
  <div>
    <div class="eyebrow">Customer Name · Workshop · March 2026</div>
    <h1>dbt Cloud Workshop:<br>Incremental Models</h1>
    <p class="subtitle">A hands-on session for the data engineering team — configuration, strategy, and production patterns</p>
  </div>
  <div class="slide-footer">
    <span class="footer-logo">dbt</span>
    <span class="slide-number">1</span>
  </div>
</section>


<!-- ═══ SLIDE — Section Divider ════════════════════════ -->
<section class="slide slide-divider">
  <h2>Why Incremental?</h2>
  <div class="slide-footer">
    <span class="footer-logo">dbt</span>
    <span class="slide-number">2</span>
  </div>
</section>


<!-- ═══ SLIDE — Content + Code ═════════════════════════ -->
<section class="slide slide-content-code">
  <div class="slide-section-label">Incremental Models</div>
  <div class="s-head">
    <div class="slide-h">The <code>incremental</code> Materialisation</div>
    <div class="slide-sub">Append or merge only new/changed rows — don't rebuild the entire table on every run</div>
  </div>
  <div class="two-col">
    <div class="body-col">
      <p class="body-text">dbt decides what to do based on whether the target table already exists:</p>
      <ul class="bullets">
        <li><strong>First run</strong> — builds the full table (same as <code>table</code>)</li>
        <li><strong>Subsequent runs</strong> — executes only the incremental logic inside <code>{% if is_incremental() %}</code></li>
        <li><strong>Full refresh</strong> — <code>dbt build --full-refresh</code> forces a rebuild</li>
      </ul>
      <p class="body-text" style="margin-top:14px">Use this for large event tables, logs, or any dataset where you only care about new records since the last run.</p>
    </div>
    <div class="code-col">
      <div class="code-panel">
        <pre class="code-block"><span class="ji">{{</span> <span class="kw">config</span>(
    materialized = <span class="st">'incremental'</span>,
    unique_key    = <span class="st">'event_id'</span>,
    on_schema_change = <span class="st">'sync_all_columns'</span>
) <span class="ji">}}</span>

<span class="kw">SELECT</span>
    event_id,
    user_id,
    event_type,
    created_at
<span class="kw">FROM</span> <span class="ji">{{ source('raw', 'events') }}</span>

<span class="ji">{% if</span> <span class="kw">is_incremental</span>() <span class="ji">%}</span>
<span class="kw">WHERE</span> created_at > (<span class="kw">SELECT MAX</span>(created_at) <span class="kw">FROM</span> <span class="ji">{{ this }}</span>)
<span class="ji">{% endif %}</span></pre>
      </div>
    </div>
  </div>
  <div class="slide-footer">
    <span class="footer-logo">dbt</span>
    <span class="slide-number">3</span>
  </div>
</section>


<!-- ═══ SLIDE — Before / After ═════════════════════════ -->
<section class="slide slide-before-after">
  <div class="slide-section-label">Migration</div>
  <div class="s-head" style="padding:36px 56px 0">
    <div class="slide-h">Replacing a Stored Procedure</div>
    <div class="slide-sub">Same logic, but now tested, documented, and CI/CD-ready</div>
  </div>
  <div class="before-after-cols">
    <div class="before-col">
      <span class="col-label">Before: SQL Server Stored Proc</span>
      <div class="code-panel border-red">
        <pre class="code-block"><span class="cm">-- sp_load_daily_sales (400 lines)</span>
<span class="cm">-- No tests. Breaks silently.</span>
<span class="cm">-- Runs nightly via SQL Agent.</span>

<span class="kw">TRUNCATE TABLE</span> dw.daily_sales;

<span class="kw">INSERT INTO</span> dw.daily_sales
<span class="kw">SELECT</span>
  s.sale_id,
  s.amount * fx.rate <span class="kw">AS</span> amount_usd,
  <span class="cm">-- 350 more lines...</span>
<span class="kw">FROM</span> raw.sales s
<span class="kw">JOIN</span> raw.fx_rates fx
  <span class="kw">ON</span> s.currency = fx.currency
  <span class="kw">AND</span> s.sale_date = fx.rate_date</pre>
      </div>
    </div>
    <div class="after-col">
      <span class="col-label">After: dbt incremental model</span>
      <div class="code-panel">
        <pre class="code-block"><span class="ji">{{</span> <span class="kw">config</span>(materialized=<span class="st">'incremental'</span>,
             unique_key=<span class="st">'sale_id'</span>) <span class="ji">}}</span>

<span class="kw">SELECT</span>
  s.sale_id,
  s.amount * fx.rate <span class="kw">AS</span> amount_usd,
  s.sale_date
<span class="kw">FROM</span> <span class="ji">{{ ref('stg_sales') }}</span> s
<span class="kw">JOIN</span> <span class="ji">{{ ref('stg_fx_rates') }}</span> fx
  <span class="kw">ON</span> s.currency = fx.currency
  <span class="kw">AND</span> s.sale_date = fx.rate_date
<span class="ji">{% if is_incremental() %}</span>
<span class="kw">WHERE</span> s.sale_date > (<span class="kw">SELECT MAX</span>(sale_date) <span class="kw">FROM</span> <span class="ji">{{ this }}</span>)
<span class="ji">{% endif %}</span></pre>
      </div>
    </div>
  </div>
  <div class="slide-footer">
    <span class="footer-logo">dbt</span>
    <span class="slide-number">4</span>
  </div>
</section>


<!-- ═══ SLIDE — Architecture (Pipeline Flow) ═══════════ -->
<section class="slide slide-arch">
  <div class="slide-section-label">Architecture</div>
  <div class="slide-h">dbt Cloud Project Structure</div>
  <div class="slide-sub" style="margin-bottom:4px">How data flows from raw sources to BI-ready marts</div>

  <div class="arch-pipeline">
    <div class="arch-box ab-source">
      <div class="ab-title">Sources</div>
      <div class="ab-sub">Fivetran / DMS<br>S3 / Kafka</div>
    </div>
    <div class="arch-arrow">→</div>
    <div class="arch-box ab-stage">
      <div class="ab-title">Staging</div>
      <div class="ab-sub">stg_*<br>1:1 source</div>
    </div>
    <div class="arch-arrow">→</div>
    <div class="arch-box ab-int">
      <div class="ab-title">Intermediate</div>
      <div class="ab-sub">int_*<br>joins + logic</div>
    </div>
    <div class="arch-arrow">→</div>
    <div class="arch-box ab-mart">
      <div class="ab-title">Marts</div>
      <div class="ab-sub">fct_* / dim_*<br>BI-optimised</div>
    </div>
    <div class="arch-arrow">→</div>
    <div class="arch-box ab-output">
      <div class="ab-title">BI / APIs</div>
      <div class="ab-sub">Tableau<br>Power BI</div>
    </div>
  </div>

  <div class="arch-layers">
    <div class="arch-layer">
      <div class="arch-layer-label">Orchestration</div>
      <div class="arch-component ac-orange">
        <div class="ac-name">dbt Cloud Scheduler</div>
        <div class="ac-desc">Jobs run on cron or triggered via API — run <code>dbt build</code> per environment</div>
      </div>
      <div class="arch-component ac-blue">
        <div class="ac-name">CI/CD — Slim CI</div>
        <div class="ac-desc">PR checks run only modified + downstream models: <code>dbt build --select state:modified+</code></div>
      </div>
    </div>
    <div class="arch-layer">
      <div class="arch-layer-label">Observability</div>
      <div class="arch-component ac-purple">
        <div class="ac-name">dbt Docs + Discovery API</div>
        <div class="ac-desc">Auto-generated lineage graph, column-level docs, test results surfaced in the catalogue</div>
      </div>
      <div class="arch-component ac-purple">
        <div class="ac-name">Source Freshness</div>
        <div class="ac-desc"><code>dbt source freshness</code> — fail jobs early if upstream data is stale</div>
      </div>
    </div>
  </div>

  <div class="slide-footer">
    <span class="footer-logo">dbt</span>
    <span class="slide-number">5</span>
  </div>
</section>


<!-- ═══ SLIDE — Numbered Recommendations ═══════════════ -->
<section class="slide slide-numbered">
  <div class="slide-section-label">Best Practices</div>
  <div class="slide-h">Incremental Model Checklist</div>

  <div class="numbered-items">
    <div class="numbered-item">
      <div class="num-badge">1</div>
      <div>
        <div class="item-title">Always define a <code>unique_key</code></div>
        <div class="item-desc">Without it, dbt appends every run. A <code>unique_key</code> enables MERGE (upsert) semantics — use your natural primary key or a surrogate from <code>dbt_utils.generate_surrogate_key()</code>.</div>
      </div>
    </div>
    <div class="numbered-item">
      <div class="num-badge">2</div>
      <div>
        <div class="item-title">Use <code>on_schema_change = 'sync_all_columns'</code> in dev</div>
        <div class="item-desc">New columns added to the model will be backfilled automatically. Switch to <code>'fail'</code> in prod if you want explicit control over schema changes.</div>
      </div>
    </div>
    <div class="numbered-item">
      <div class="num-badge">3</div>
      <div>
        <div class="item-title">Set <code>full_refresh = false</code> on large fact tables</div>
        <div class="item-desc">Protects billion-row tables from accidental full rebuilds. Override per-job in the scheduler using <code>--full-refresh</code> flag only when explicitly needed.</div>
      </div>
    </div>
  </div>

  <div class="slide-footer">
    <span class="footer-logo">dbt</span>
    <span class="slide-number">6</span>
  </div>
</section>


<!-- ═══ SLIDE — Three Column ════════════════════════════ -->
<section class="slide slide-3col">
  <div class="slide-section-label">Architecture</div>
  <div class="slide-h">Layer Responsibilities</div>

  <div class="three-col" style="margin-top:32px">
    <div class="col-item">
      <div class="col-icon">🔵</div>
      <div class="col-head">Staging <code style="font-size:.75em">stg_*</code></div>
      <div class="col-body">
        One model per source table. Rename columns, cast types, apply light filtering (remove deleted records). <strong>No joins. No business logic.</strong> Materialise as <code>view</code> — always reflects latest raw data.
      </div>
    </div>
    <div class="col-item">
      <div class="col-icon">🟣</div>
      <div class="col-head">Intermediate <code style="font-size:.75em">int_*</code></div>
      <div class="col-body">
        Cross-source joins, deduplication, enrichment, window functions. Business logic that doesn't belong in a mart but is too complex for staging. Materialise as <code>view</code> or <code>ephemeral</code>.
      </div>
    </div>
    <div class="col-item">
      <div class="col-icon">🟠</div>
      <div class="col-head">Marts <code style="font-size:.75em">fct_* dim_*</code></div>
      <div class="col-body">
        BI-optimised fact and dimension tables. Every column documented in YAML. <code>fct_*</code> as <code>incremental</code> for large tables. <code>dim_*</code> as <code>table</code> (full refresh, typically small).
      </div>
    </div>
  </div>

  <div class="slide-footer">
    <span class="footer-logo">dbt</span>
    <span class="slide-number">7</span>
  </div>
</section>


<!-- ═══ SLIDE — Full-slide code ═════════════════════════ -->
<section class="slide slide-code-full">
  <div class="slide-section-label">Implementation</div>
  <div class="s-head">
    <div class="slide-h">Snapshot: SCD Type 2 in 15 Lines</div>
  </div>
  <div class="full-code-wrap">
    <div class="code-panel">
      <pre class="code-block"><span class="cm">{# snapshots/snp_dim_customer.sql #}</span>

<span class="ji">{% snapshot</span> <span class="kw">snp_dim_customer</span> <span class="ji">%}</span>

<span class="ji">{{</span>
    <span class="kw">config</span>(
        target_schema  = <span class="st">'snapshots'</span>,
        unique_key     = <span class="st">'customer_id'</span>,
        strategy       = <span class="st">'timestamp'</span>,
        updated_at     = <span class="st">'updated_at'</span>,
    )
<span class="ji">}}</span>

<span class="kw">SELECT</span> * <span class="kw">FROM</span> <span class="ji">{{ source('crm', 'customers') }}</span>

<span class="ji">{% endsnapshot %}</span>

<span class="cm">-- dbt adds automatically: dbt_scd_id, dbt_updated_at, dbt_valid_from, dbt_valid_to</span>
<span class="cm">-- Query point-in-time: WHERE dbt_valid_from <= '2024-06-01' AND (dbt_valid_to > '2024-06-01' OR dbt_valid_to IS NULL)</span></pre>
    </div>
  </div>
  <div class="slide-footer">
    <span class="footer-logo">dbt</span>
    <span class="slide-number">9</span>
  </div>
</section>


<!-- ═══ SLIDE — Media ═══════════════════════════════════ -->
<section class="slide slide-media">
  <div class="slide-section-label">Product Walkthrough</div>
  <div class="s-head">
    <div class="slide-h">dbt Cloud Job Details in Context</div>
    <div class="slide-sub">Use sourced screenshots or diagrams when the visual state teaches faster than prose alone</div>
  </div>
  <div class="media-wrap">
    <div class="media-stage">
      <img alt="dbt Cloud job details screenshot" src="data:image/gif;base64,REPLACE_WITH_EMBEDDED_MEDIA">
    </div>
    <div class="media-notes">
      <p class="body-text">A media slide works best for:</p>
      <ul class="bullets">
        <li>Docs screenshots that orient the audience to a specific workflow or UI state</li>
        <li>Blog illustrations that clarify architecture, rollout stages, or feature behavior</li>
        <li>Animated GIFs where the motion itself explains the interaction</li>
      </ul>
      <div class="media-caption">Caption: Keep captions short. Explain what the audience should notice in the image or animation.</div>
    </div>
  </div>
  <div class="slide-footer">
    <span class="footer-logo">dbt</span>
    <span class="slide-number">8</span>
  </div>
</section>


<!-- ═══ SLIDE — Media + Code ═══════════════════════════ -->
<section class="slide slide-media-code">
  <div class="slide-section-label">Implementation</div>
  <div class="s-head">
    <div class="slide-h">Connect the Workflow to the Config</div>
    <div class="slide-sub">Pair a sourced visual with the smallest code or YAML excerpt that explains how it is configured</div>
  </div>
  <div class="media-code-wrap">
    <div class="media-code-visual">
      <div class="media-stage">
        <img alt="dbt Cloud environment screenshot" src="data:image/png;base64,REPLACE_WITH_EMBEDDED_MEDIA">
      </div>
      <div class="media-caption">Caption: Use the visual to anchor the explanation, then use the code panel to show the implementation detail.</div>
    </div>
    <div class="media-code-code">
      <div class="code-panel">
        <pre class="code-block"><span class="cm"># Example: keep the excerpt short and technically faithful</span>
<span class="ji">{{</span> <span class="kw">config</span>(
    materialized = <span class="st">'incremental'</span>,
    unique_key = <span class="st">'order_id'</span>
) <span class="ji">}}</span>

<span class="kw">select</span> * <span class="kw">from</span> <span class="ji">{{ ref('stg_orders') }}</span></pre>
      </div>
    </div>
  </div>
  <div class="slide-footer">
    <span class="footer-logo">dbt</span>
    <span class="slide-number">10</span>
  </div>
</section>


<!-- ═══ SLIDE — Content only ════════════════════════════ -->
<section class="slide slide-content">
  <div class="slide-section-label">dbt Cloud IDE</div>
  <div class="slide-h" style="margin-bottom:20px">The Cloud IDE — Zero Local Setup</div>

  <p class="body-text">Engineers write, run, and test dbt models directly in the browser. No local Python environment, no git config, no dbt CLI install required.</p>

  <ul class="bullets" style="margin-top:20px">
    <li><strong>Version-controlled by default</strong> — every IDE session operates on a branch; open a PR directly from the IDE</li>
    <li><strong>Lineage graph in-context</strong> — click any node to see its parents, children, and test results without leaving the editor</li>
    <li><strong>Invocation history</strong> — every <code>dbt run</code> or <code>dbt test</code> logged with timing, row counts, and error detail</li>
    <li><strong>Defer to production</strong> — run only your changed model; upstream deps resolve against the prod manifest automatically</li>
  </ul>

  <div class="slide-footer">
    <span class="footer-logo">dbt</span>
    <span class="slide-number">11</span>
  </div>
</section>


</div><!-- /.deck -->

<div id="nav">
  <button id="prev-btn">&#8249;</button>
  <span id="counter">1 / 11</span>
  <button id="next-btn">&#8250;</button>
  <button id="fullscreen-btn" style="font-size:16px">&#x26F6;</button>
</div>

<script>
(function(){
  const slides=[...document.querySelectorAll('.slide')];
  const counter=document.getElementById('counter');
  const prev=document.getElementById('prev-btn');
  const next=document.getElementById('next-btn');
  const fs=document.getElementById('fullscreen-btn');
  let cur=0;

  function scale(){
    const s=Math.min(window.innerWidth/1280,window.innerHeight/720);
    slides.forEach(sl=>sl.style.transform=`scale(${s})`);
  }
  function go(n){
    slides[cur].classList.remove('active');
    cur=Math.max(0,Math.min(n,slides.length-1));
    slides[cur].classList.add('active');
    counter.textContent=`${cur+1} / ${slides.length}`;
    prev.disabled=cur===0;
    next.disabled=cur===slides.length-1;
  }
  prev.addEventListener('click',()=>go(cur-1));
  next.addEventListener('click',()=>go(cur+1));
  fs.addEventListener('click',()=>document.fullscreenElement?document.exitFullscreen():document.documentElement.requestFullscreen());
  document.addEventListener('keydown',e=>{
    if(e.key==='ArrowRight'||e.key===' '){e.preventDefault();go(cur+1);}
    if(e.key==='ArrowLeft'){e.preventDefault();go(cur-1);}
    if(e.key==='f'||e.key==='F') fs.click();
  });
  window.addEventListener('resize',scale);
  scale(); go(0);
})();
</script>
</body>
</html>
```
