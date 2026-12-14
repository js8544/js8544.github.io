---
layout: post
title: "How to Get AI to Build Good Artifacts"
title_translated: "如何让 AI 做出好的 Artifact"
categories: blog
excerpt: "How to get AI agents to build real webpages, data briefs, and 60fps mini-games—plus an open-source skill pack with 14 zero-build references."
tags: [AI, artifacts, design, agents]
date: 2026-12-13
---
{% raw %}
{::nomarkdown}
<style>
.ml-art {
  --bg: #FAF8F4;
  --surface: #FFFFFF;
  --surface-2: rgba(232, 220, 200, 0.35);
  --ink: #142247;
  --ink-2: #55607D;
  --mute: #55607D;
  --line: rgba(20, 34, 71, 0.12);
  --line-2: rgba(20, 34, 71, 0.24);
  --brand: #142247;
  --oat: #E8DCC8;
  --signal: #EAFE67;
  --good: #142247;
  --good-bg: #EAFE67;
  --bad: #55607D;
  --bad-bg: #E8DCC8;
  --font: "Outfit", "Noto Sans SC", "PingFang SC", "Hiragino Sans GB", "Microsoft YaHei", system-ui, sans-serif;
  --mono: "JetBrains Mono", ui-monospace, Menlo, Consolas, monospace;
}
@media (prefers-color-scheme: dark) {
  :root:not([data-theme="light"]) .ml-art {
    --bg: #142247;
    --surface: rgba(255, 255, 255, 0.05);
    --surface-2: rgba(232, 220, 200, 0.12);
    --ink: #FFFFFF;
    --ink-2: #E8DCC8;
    --mute: rgba(232, 220, 200, 0.78);
    --line: rgba(232, 220, 200, 0.16);
    --line-2: rgba(232, 220, 200, 0.32);
    --brand: #EAFE67;
    --good: #142247;
    --good-bg: #EAFE67;
    --bad: #E8DCC8;
    --bad-bg: rgba(232, 220, 200, 0.18);
    color-scheme: dark;
  }
}
:root[data-theme="dark"] .ml-art,
:root[data-shown-theme="dark"] .ml-art {
  --bg: #142247;
  --surface: rgba(255, 255, 255, 0.05);
  --surface-2: rgba(232, 220, 200, 0.12);
  --ink: #FFFFFF;
  --ink-2: #E8DCC8;
  --mute: rgba(232, 220, 200, 0.78);
  --line: rgba(232, 220, 200, 0.16);
  --line-2: rgba(232, 220, 200, 0.32);
  --brand: #EAFE67;
  --good: #142247;
  --good-bg: #EAFE67;
  --bad: #E8DCC8;
  --bad-bg: rgba(232, 220, 200, 0.18);
}
.ml-art a { color: inherit; text-decoration: none; border-bottom: 1px solid var(--line-2); overflow-wrap: anywhere; }
.ml-art a:hover { border-color: var(--ink); }
.ml-art { flex-direction: column; gap: 22px; min-width: 0; }
.ml-art > * { min-width: 0; }
.ml-art .kicker { font: 600 12.5px/1.2 var(--mono); letter-spacing: 0.06em; text-transform: uppercase; color: var(--mute); margin: 0; }
.ml-art .title { font-size: 34px; line-height: 1.22; font-weight: 700; margin: -10px 0 0; letter-spacing: -0.025em; text-wrap: balance; }
.ml-art .subtitle { font-size: 17px; line-height: 1.65; color: var(--ink-2); margin: -8px 0 0; }
.ml-art .meta-row { display: flex; flex-wrap: wrap; align-items: center; gap: 8px 18px; font-size: 13.5px; color: var(--mute); padding-bottom: 18px; border-bottom: 1px solid var(--line); }
.ml-art h2 { font-size: 22px; line-height: 1.35; font-weight: 700; letter-spacing: -0.015em; margin: 36px 0 0; padding-top: 24px; border-top: 1px solid var(--line); text-wrap: balance; }
.ml-art h3 { font-size: 17px; line-height: 1.4; font-weight: 600; margin: 12px 0 0; }
.ml-art p { margin: 0; color: var(--ink-2); }
.ml-art p strong, .ml-art p b { color: var(--ink); font-weight: 600; }
.ml-art .wide { margin: 6px -140px; }
@media (max-width: 1080px) {
.ml-art .wide { margin: 6px -48px; }
}
@media (max-width: 860px) {
.ml-art .wide { margin: 6px 0; }
}
.ml-art .kpi-strip { display: grid;
  grid-template-columns: repeat(4, minmax(0, 1fr));
  border-top: 1.5px solid var(--ink);
  border-bottom: 1px solid var(--line);
  margin: 4px 0; }
.ml-art .kpi { padding: 16px 14px 16px 0; border-right: 1px solid var(--line); display: flex; flex-direction: column; gap: 4px; }
.ml-art .kpi:not(:first-child) { padding-left: 16px; }
.ml-art .kpi:last-child { border-right: 0; padding-right: 0; }
.ml-art .kpi-num { font: 700 24px/1.15 var(--mono); color: var(--ink); font-variant-numeric: tabular-nums; letter-spacing: -0.02em; }
.ml-art .kpi-lbl { font-size: 13px; line-height: 1.45; color: var(--mute); }
.ml-art .kpi-delta { font: 600 12px/1.3 var(--mono); color: var(--brand); }
@media (max-width: 720px) {
.ml-art .kpi-strip { grid-template-columns: repeat(2, minmax(0, 1fr)); }
.ml-art .kpi { padding: 14px 10px 14px 0; border-bottom: 1px solid var(--line); }
.ml-art .kpi:nth-child(2n) { border-right: 0; padding-left: 14px; }
.ml-art .kpi:nth-child(2n+1) { padding-left: 0; }
.ml-art .kpi:nth-last-child(-n+2) { border-bottom: 0; }
}
.ml-art .viz-box { background: var(--surface);
  border: 1px solid var(--line);
  border-radius: 10px;
  padding: 20px 22px 16px;
  display: flex;
  flex-direction: column;
  gap: 12px; }
.ml-art .viz-head { display: flex; flex-wrap: wrap; align-items: baseline; justify-content: space-between; gap: 6px 16px; }
.ml-art .viz-title { font-size: 15.5px; font-weight: 700; color: var(--ink); }
.ml-art .viz-sub { font-size: 13px; color: var(--mute); }
.ml-art .viz-svg { display: block; width: 100%; height: auto; }
.ml-art .viz-note { font-size: 12.5px; line-height: 1.6; color: var(--mute); border-top: 1px solid var(--line); padding-top: 10px; }
.ml-art .viz-grid-2 { display: grid; grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 16px; }
@media (max-width: 760px) {
.ml-art .viz-grid-2 { grid-template-columns: 1fr; }
}
.ml-art .ba-block { display: flex; flex-direction: column; gap: 10px; }
.ml-art .ba-head { display: flex; flex-wrap: wrap; align-items: baseline; justify-content: space-between; gap: 6px 16px; }
.ml-art .ba-title { font-size: 17px; font-weight: 700; color: var(--ink); }
.ml-art .ba-stat { font: 600 12.5px/1.3 var(--mono); color: var(--good); background: var(--good-bg); padding: 3px 9px; border-radius: 4px; }
.ml-art .ba-stage { position: relative;
  width: 100%;
  aspect-ratio: 10 / 11;
  overflow: clip;
  border: 1px solid var(--line-2);
  border-radius: 8px;
  background: var(--surface);
  user-select: none;
  touch-action: pan-y;
  --pos: 50%; }
.ml-art .ba-stage img { position: absolute;
  inset: 0;
  width: 100%;
  height: 100%;
  object-fit: contain;
  object-position: top center;
  display: block;
  pointer-events: none; }
.ml-art .ba-stage .ba-before-wrap { position: absolute;
  inset: 0;
  clip-path: inset(0 calc(100% - var(--pos)) 0 0); }
.ml-art .ba-divider { position: absolute;
  top: 0;
  bottom: 0;
  left: var(--pos);
  width: 2px;
  padding: 56px 0;
  background: #142247;
  box-shadow: 0 0 0 1px rgba(255,255,255,0.85);
  pointer-events: none; }
.ml-art .ba-knob { position: sticky;
  top: 48vh;
  margin-left: -17px;
  width: 36px;
  height: 36px;
  border-radius: 50%;
  background: #EAFE67;
  color: #142247;
  border: 2px solid #142247;
  display: flex;
  align-items: center;
  justify-content: center;
  font: 700 13px/1 var(--mono);
  box-shadow: 0 4px 14px rgba(20, 34, 71, 0.28); }
.ml-art .ba-tag { position: absolute;
  top: 10px;
  padding: 3px 9px;
  border-radius: 4px;
  font: 600 11.5px/1.3 var(--mono);
  letter-spacing: 0.03em;
  pointer-events: none; }
.ml-art .ba-tag.is-before { left: 10px; background: rgba(20, 34, 71, 0.82); color: #FFFFFF; }
.ml-art .ba-tag.is-after { right: 10px; background: #EAFE67; color: #142247; border: 1px solid rgba(20, 34, 71, 0.25); }
.ml-art .ba-range { position: absolute;
  inset: 0;
  width: 100%;
  height: 100%;
  margin: 0;
  opacity: 0;
  cursor: ew-resize;
  z-index: 5; }
.ml-art .ba-meta { display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 10px 20px;
  font-size: 14px;
  line-height: 1.65;
  color: var(--ink-2);
  padding: 2px 2px 0; }
.ml-art .ba-meta b { color: var(--ink); }
.ml-art .ba-links { display: flex; flex-wrap: wrap; align-items: center; gap: 10px 20px; font-size: 14px; padding-top: 2px; }
.ml-art .ba-links a { font-weight: 600; color: var(--ink); }
.ml-art .ba-links .ba-hint { margin-left: auto; font-size: 12.5px; color: var(--mute); }
@media (max-width: 700px) {
.ml-art .ba-meta { grid-template-columns: 1fr; gap: 6px; }
.ml-art .ba-links .ba-hint { margin-left: 0; width: 100%; }
}
.ml-art .method-grid { display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 14px; }
@media (max-width: 720px) {
.ml-art .method-grid { grid-template-columns: 1fr; }
}
.ml-art .m-card { border: 1px solid var(--line);
  border-radius: 8px;
  padding: 16px 18px;
  background: var(--surface);
  display: flex;
  flex-direction: column;
  gap: 6px; }
.ml-art .m-num { font: 700 12px/1.2 var(--mono); color: var(--brand); letter-spacing: 0.04em; }
.ml-art .m-title { font-size: 15.5px; font-weight: 700; color: var(--ink); line-height: 1.35; }
.ml-art .m-copy { font-size: 13.5px; line-height: 1.65; color: var(--ink-2); }
.ml-art .m-table-wrap { overflow-x: auto; -webkit-overflow-scrolling: touch; }
.ml-art .m-table { width: 100%; border-collapse: collapse; font-size: 13.5px; line-height: 1.55; }
.ml-art .m-table th { text-align: left; font-size: 12px; font-weight: 700; font-family: var(--mono); color: var(--mute); padding: 8px 10px; border-bottom: 1.5px solid var(--ink); white-space: nowrap; }
.ml-art .m-table td { padding: 10px 10px; border-bottom: 1px solid var(--line); vertical-align: top; color: var(--ink-2); }
.ml-art .m-table td:first-child { font-weight: 600; color: var(--ink); white-space: nowrap; }
.ml-art .m-table td.m-bad { color: var(--bad); }
.ml-art .m-table td.m-good { color: var(--ink); font-weight: 500; }
.ml-art .worlds { display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: 12px; }
@media (max-width: 720px) {
.ml-art .worlds { grid-template-columns: repeat(2, minmax(0, 1fr)); }
}
@media (max-width: 480px) {
.ml-art .worlds { grid-template-columns: 1fr; }
}
.ml-art .world { border: 1px solid var(--line);
  border-radius: 8px;
  overflow: hidden;
  background: var(--surface);
  display: flex;
  flex-direction: column; }
.ml-art .world-sw { padding: 12px 14px;
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 8px;
  min-height: 56px; }
.ml-art .world-name { font-size: 13.5px; font-weight: 700; line-height: 1.25; }
.ml-art .world-dots { display: flex; gap: 4px; flex: none; }
.ml-art .world-dots i { width: 14px; height: 14px; border-radius: 50%; border: 1px solid rgba(128,128,128,0.35); display: block; }
.ml-art .world-desc { padding: 10px 14px 12px; font-size: 12.5px; line-height: 1.55; color: var(--mute); }
.ml-art .showcase-grid { display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 18px; }
@media (max-width: 720px) {
.ml-art .showcase-grid { grid-template-columns: 1fr; }
}
.ml-art .sc-card { border: 1px solid var(--line);
  border-radius: 10px;
  overflow: hidden;
  background: var(--surface);
  display: flex;
  flex-direction: column; }
.ml-art .sc-card img { display: block; width: 100%; height: auto; aspect-ratio: 16 / 10; object-fit: cover; object-position: top center; border-bottom: 1px solid var(--line); }
.ml-art .sc-body { padding: 14px 16px 16px; display: flex; flex-direction: column; gap: 8px; flex: 1; }
.ml-art .sc-title { font-size: 16px; font-weight: 700; color: var(--ink); }
.ml-art .sc-copy { font-size: 13.5px; line-height: 1.6; color: var(--ink-2); }
.ml-art .sc-links { margin-top: auto; padding-top: 4px; display: flex; flex-wrap: wrap; gap: 10px 16px; font-size: 13.5px; font-weight: 600; }
.ml-art .games-fig { border: 1px solid var(--line);
  border-radius: 10px;
  overflow: hidden;
  background: var(--surface); }
.ml-art .games-fig img { display: block; width: 100%; height: auto; border-bottom: 1px solid var(--line); }
.ml-art .games-cap { padding: 14px 18px 16px; display: flex; flex-direction: column; gap: 8px; font-size: 14px; color: var(--ink-2); }
.ml-art .games-links { display: flex; flex-wrap: wrap; gap: 10px 20px; font-weight: 600; color: var(--ink); }
.ml-art pre { margin: 0; padding: 14px 16px; background: var(--surface); border: 1px solid var(--line); border-radius: 8px; color: var(--ink); font-family: var(--mono); font-size: 13px; line-height: 1.7; overflow-x: auto; max-width: 100%; }
.ml-art code { font-family: var(--mono); font-size: 0.88em; background: var(--surface-2); padding: 1px 5px; border-radius: 3px; color: var(--ink); }
.ml-art pre code { background: none; padding: 0; font-size: inherit; }
.ml-art .repo { border-top: 1.5px solid var(--ink); padding-top: 18px; display: flex; flex-direction: column; gap: 12px; }
.ml-art .repo-links { display: flex; flex-wrap: wrap; gap: 8px 18px; font-size: 14px; }
@media (max-width: 640px) {
.ml-art .title { font-size: 26px; }
.ml-art h2 { font-size: 20px; }
.ml-art .viz-box { padding: 14px 14px 12px; }
}

.post-article:has(.ml-art) { max-width: 100%; }
.ml-art { display: flex; flex-direction: column; gap: 22px; min-width: 0; }
.ml-art > * { min-width: 0; }
.ml-art .wide { margin: 6px 0; }
.ml-art p { margin: 0; }
.ml-art h2 { margin: 38px 0 0; }
.ml-art h3 { margin: 0; }
.ml-art img { margin: 0; border-radius: 0; max-width: 100%; }
.ml-art table { display: table; width: 100%; margin: 0; }
.ml-art .ml-origin { font-size: 13.5px; color: var(--mute); margin: -6px 0 4px; }

</style>
<div class="ml-art">
<p class="ml-origin">Originally published on <a href="https://miulab.ai/artifacts/">Miu Lab</a>.</p>
<p class="subtitle">While building webpage, data brief, and mini-game delivery for our personal agent (Miu), we replaced vague taste adjectives with atomic runtime primitives, concrete bad-vs-good references, and a headless screenshot self-check loop. Below are the real measured numbers, architecture diagrams, interactive comparisons, and our latest live artifacts.</p>
  <div class="meta-row">
    <span>Miu Lab · 2026-12-14</span>
    <span><a href="#compare-en">4 Interactive Comparisons</a></span>
    <span><a href="#method-en">Methodology</a></span>
    <span><a href="#pipeline-en">Pipeline Flowchart</a></span>
    <span><a href="#latest-en">Benchmarks &amp; Games</a></span>
    <span><a href="https://github.com/miulab-ai/miu-artifacts" target="_blank" rel="noopener">GitHub Repo ↗</a></span>
  </div>

  <!-- Real Measured Top KPI Strip -->
  <div class="kpi-strip" aria-label="Measured benchmarks">
    <div class="kpi">
      <span class="kpi-num">1191→192px</span>
      <span class="kpi-delta">-84% scroll to product</span>
      <span class="kpi-lbl">Distance to first real machine photo in the espresso guide</span>
    </div>
    <div class="kpi">
      <span class="kpi-num">-54%</span>
      <span class="kpi-delta">avg across 4 cases</span>
      <span class="kpi-lbl">Reduction in redundant UI text without cutting specs</span>
    </div>
    <div class="kpi">
      <span class="kpi-num">15→60 fps</span>
      <span class="kpi-delta">locked on mobile</span>
      <span class="kpi-lbl">Offscreen sprite caching vs per-frame Canvas filters</span>
    </div>
    <div class="kpi">
      <span class="kpi-num">1.6 ms</span>
      <span class="kpi-delta">was ~900 ms blocked</span>
      <span class="kpi-lbl">Text-selection annotation sheet open latency</span>
    </div>
  </div>

  <p>Early on we tried writing "good taste," "keep it clean," and "avoid AI slop" in our system prompt—and almost nothing changed. Models already know CSS; their statistical average simply converges on a generic SaaS landing page: dark hero banners, nested rounded white cards, pill badges, fake window dots, and the same KPIs repeated twice.</p>
  <p>We ran our four real everyday tasks—both the initial <b>Before</b> outputs and the latest <b>After</b> rebuilds—through headless Chrome at a 1120×700 desktop viewport to measure the exact difference:</p>

  <!-- DATA VIZ 1 (EN) -->
  <div class="wide">
    <div class="viz-box">
      <div class="viz-head">
        <span class="viz-title">Fig 1 · Measured Before vs After DOM Telemetry (1120×700 Viewport)</span>
        <span class="viz-sub">Collected directly from the 8 live HTML pages hosted on this page</span>
      </div>
      <div class="viz-grid-2">
        <svg class="viz-svg" viewBox="0 0 460 235" role="img" aria-label="Distance in pixels to first core photo or interactive diagram">
          <text x="0" y="16" font-size="12.5" font-weight="700" fill="var(--ink)">Distance to first core photo / diagram (px, lower is better)</text>
          <line x1="274" y1="32" x2="274" y2="198" stroke="var(--mute)" stroke-width="1.2" stroke-dasharray="4 3" opacity="0.75"/>
          <text x="278" y="42" font-size="10.5" font-weight="600" fill="var(--oat)">700px fold (pushed off-screen →)</text>
          <g stroke="var(--line)" stroke-width="1">
            <line x1="96" y1="48" x2="96" y2="198"/>
            <line x1="198" y1="48" x2="198" y2="198" stroke-dasharray="2 3"/>
            <line x1="299" y1="48" x2="299" y2="198" stroke-dasharray="2 3"/>
            <line x1="401" y1="48" x2="401" y2="198" stroke-dasharray="2 3"/>
          </g>
          <g font-size="11" fill="var(--mute)" font-family="var(--mono)">
            <text x="96" y="213" text-anchor="middle">0</text>
            <text x="198" y="213" text-anchor="middle">400px</text>
            <text x="299" y="213" text-anchor="middle">800px</text>
            <text x="401" y="213" text-anchor="middle">1200px</text>
          </g>
          <text x="88" y="76" text-anchor="end" font-size="12.5" font-weight="600" fill="var(--ink)">Espresso</text>
          <line x1="145" y1="72" x2="398" y2="72" stroke="var(--ink)" stroke-width="3" opacity="0.45"/>
          <circle cx="398" cy="72" r="5.5" fill="var(--oat)"/>
          <circle cx="145" cy="72" r="6" fill="var(--ink)"/>
          <text x="408" y="76" font-size="11" font-family="var(--mono)" fill="var(--oat)">1191</text>
          <text x="145" y="60" text-anchor="middle" font-size="11" font-weight="700" font-family="var(--mono)" fill="var(--ink)">192 (-84%)</text>

          <text x="88" y="122" text-anchor="end" font-size="12.5" font-weight="600" fill="var(--ink)">Attention</text>
          <line x1="179" y1="118" x2="334" y2="118" stroke="var(--ink)" stroke-width="3" opacity="0.45"/>
          <circle cx="334" cy="118" r="5.5" fill="var(--oat)"/>
          <circle cx="179" cy="118" r="6" fill="var(--ink)"/>
          <text x="344" y="122" font-size="11" font-family="var(--mono)" fill="var(--oat)">937</text>
          <text x="179" y="106" text-anchor="middle" font-size="11" font-weight="700" font-family="var(--mono)" fill="var(--ink)">328 (-65%)</text>

          <text x="88" y="168" text-anchor="end" font-size="12.5" font-weight="600" fill="var(--ink)">P&amp;L Model</text>
          <line x1="167" y1="164" x2="232" y2="164" stroke="var(--ink)" stroke-width="3" opacity="0.45"/>
          <circle cx="232" cy="164" r="5.5" fill="var(--oat)"/>
          <circle cx="167" cy="164" r="6" fill="var(--ink)"/>
          <text x="242" y="168" font-size="11" font-family="var(--mono)" fill="var(--oat)">535</text>
          <text x="167" y="152" text-anchor="middle" font-size="11" font-weight="700" font-family="var(--mono)" fill="var(--ink)">278 (-48%)</text>

          <circle cx="102" cy="228" r="4.5" fill="var(--oat)"/><text x="112" y="232" font-size="11.5" fill="var(--mute)">Before</text>
          <circle cx="185" cy="228" r="4.5" fill="var(--ink)"/><text x="195" y="232" font-size="11.5" fill="var(--mute)">After (latest)</text>
        </svg>

        <svg class="viz-svg" viewBox="0 0 460 235" role="img" aria-label="Visible text volume Before vs After">
          <text x="0" y="16" font-size="12.5" font-weight="700" fill="var(--ink)">Visible copy volume (cutting fluff, keeping specs)</text>
          <g stroke="var(--line)" stroke-width="1">
            <line x1="88" y1="36" x2="88" y2="198"/>
            <line x1="210" y1="36" x2="210" y2="198" stroke-dasharray="2 3"/>
            <line x1="332" y1="36" x2="332" y2="198" stroke-dasharray="2 3"/>
          </g>
          <g font-size="11" fill="var(--mute)" font-family="var(--mono)">
            <text x="88" y="213" text-anchor="middle">0</text>
            <text x="210" y="213" text-anchor="middle">2,000</text>
            <text x="332" y="213" text-anchor="middle">4,000</text>
          </g>
          <text x="80" y="59" text-anchor="end" font-size="12.5" font-weight="600" fill="var(--ink)">Espresso</text>
          <rect x="88" y="42" width="310" height="12" rx="2" fill="var(--oat)" opacity="0.38"/>
          <rect x="88" y="56" width="111" height="12" rx="2" fill="var(--ink)"/>
          <text x="403" y="52" font-size="11" font-family="var(--mono)" fill="var(--mute)">5,096</text>
          <text x="205" y="66" font-size="11" font-weight="700" font-family="var(--mono)" fill="var(--ink)">1,822 (-64%)</text>

          <text x="80" y="99" text-anchor="end" font-size="12.5" font-weight="600" fill="var(--ink)">Attention</text>
          <rect x="88" y="82" width="197" height="12" rx="2" fill="var(--oat)" opacity="0.38"/>
          <rect x="88" y="96" width="53" height="12" rx="2" fill="var(--ink)"/>
          <text x="291" y="92" font-size="11" font-family="var(--mono)" fill="var(--mute)">3,242</text>
          <text x="147" y="106" font-size="11" font-weight="700" font-family="var(--mono)" fill="var(--ink)">868 (-73%)</text>

          <text x="80" y="139" text-anchor="end" font-size="12.5" font-weight="600" fill="var(--ink)">P&amp;L Model</text>
          <rect x="88" y="122" width="177" height="12" rx="2" fill="var(--oat)" opacity="0.38"/>
          <rect x="88" y="136" width="106" height="12" rx="2" fill="var(--ink)"/>
          <text x="271" y="132" font-size="11" font-family="var(--mono)" fill="var(--mute)">2,917</text>
          <text x="200" y="146" font-size="11" font-weight="700" font-family="var(--mono)" fill="var(--ink)">1,737 (-40%)</text>

          <text x="80" y="179" text-anchor="end" font-size="12.5" font-weight="600" fill="var(--ink)">Invitation</text>
          <rect x="88" y="162" width="70" height="12" rx="2" fill="var(--oat)" opacity="0.38"/>
          <rect x="88" y="176" width="43" height="12" rx="2" fill="var(--ink)"/>
          <text x="164" y="172" font-size="11" font-family="var(--mono)" fill="var(--mute)">1,145</text>
          <text x="137" y="186" font-size="11" font-weight="700" font-family="var(--mono)" fill="var(--ink)">701 (-39%)</text>

          <rect x="88" y="222" width="12" height="8" rx="1.5" fill="var(--oat)" opacity="0.45"/><text x="105" y="230" font-size="11.5" fill="var(--mute)">Before</text>
          <rect x="165" y="222" width="12" height="8" rx="1.5" fill="var(--ink)"/><text x="182" y="230" font-size="11.5" fill="var(--mute)">After</text>
        </svg>
      </div>
      <div class="viz-note">The invitation already showed a photo above the fold; its win was de-shelling (nested shadow cards 6→0, pill chips 20→1). Across the other three cases, total scroll height shrank by an average of 44% (Espresso 4,663→2,762px, Attention 4,706→2,000px, P&amp;L 3,062→1,834px).</div>
    </div>
  </div>

  <h2 id="compare-en">Four real cases: drag to compare Before vs Latest After</h2>
  <p>Every After demo below is updated to our latest <b>Miu Brand Kit 1.0 + living-eye cat marks + <code>miulab.ai</code> lockup</b>. Drag the center handle on any pair, or open both live pages directly to interact with them.</p>

  <div class="wide ba-block">
    <div class="ba-head">
      <span class="ba-title">01 · Product Buying Guide ($450–$850 Home Espresso Machines)</span>
      <span class="ba-stat">First photo 1191→192px · Copy -64%</span>
    </div>
    <div class="ba-stage" data-ba>
      <img src="/images/blog/miu-artifacts/espresso-after.webp?v=tall2" alt="Latest espresso buying guide after rebuild" width="1120" height="1232" fetchpriority="high">
      <div class="ba-before-wrap"><img src="/images/blog/miu-artifacts/espresso-before.webp?v=tall2" alt="Initial espresso buying guide before rebuild" width="1120" height="1232" fetchpriority="high"></div>
      <div class="ba-divider"><span class="ba-knob">↔</span></div>
      <span class="ba-tag is-before">BEFORE</span>
      <span class="ba-tag is-after">AFTER · LATEST</span>
      <input class="ba-range" type="range" min="0" max="100" value="48" aria-label="Compare espresso buying guide before and after">
    </div>
    <div class="ba-meta">
      <div><b>Before:</b> Dark hero banner, five pill nav links, four stat cards, and two preamble paragraphs push the actual product photos down past 1,190px.</div>
      <div><b>Latest After:</b> Opens straight into real machine photos, prices, one pro/con, a diff-only spec table, and a 3-year total-cost calculator in Miu 85/10/5 light mode.</div>
    </div>
    <div class="ba-links">
      <a href="https://miulab.ai/artifacts/demos/en/espresso-before/" target="_blank" rel="noopener" target="_blank" rel="noopener">Open Before ↗</a>
      <a href="https://miulab.ai/artifacts/demos/en/espresso-after/" target="_blank" rel="noopener" target="_blank" rel="noopener">Open Latest After ↗</a>
      <span class="ba-hint">← Drag handle above to compare →</span>
    </div>
  </div>

  <div class="wide ba-block">
    <div class="ba-head">
      <span class="ba-title">02 · Event Invitation (30th Birthday Winter Supper)</span>
      <span class="ba-stat">Shadow cards 6→0 · Pills 20→1</span>
    </div>
    <div class="ba-stage" data-ba>
      <img src="/images/blog/miu-artifacts/invite-after.webp?v=tall2" alt="Latest winter dinner invitation on continuous cotton paper" width="1120" height="1232" loading="lazy">
      <div class="ba-before-wrap"><img src="/images/blog/miu-artifacts/invite-before.webp?v=tall2" alt="Initial winter dinner invitation with nested cards and fake wax seal" width="1120" height="1232" loading="lazy"></div>
      <div class="ba-divider"><span class="ba-knob">↔</span></div>
      <span class="ba-tag is-before">BEFORE</span>
      <span class="ba-tag is-after">AFTER · LATEST</span>
      <input class="ba-range" type="range" min="0" max="100" value="48" aria-label="Compare winter invitation before and after">
    </div>
    <div class="ba-meta">
      <div><b>Before:</b> Four nested white cards floating on dark pine, a translucent pill stamped over the photo, a fake red wax seal, and raw technical copy (<code>.ics</code>) on buttons.</div>
      <div><b>Latest After:</b> Keeps its own warm cotton paper world (zero forced brand colors), crisp hairline rules, unobstructed candlelit photo, and a quiet <code>Miu-F · miulab.ai</code> footer mark.</div>
    </div>
    <div class="ba-links">
      <a href="https://miulab.ai/artifacts/demos/en/invite-before/" target="_blank" rel="noopener" target="_blank" rel="noopener">Open Before ↗</a>
      <a href="https://miulab.ai/artifacts/demos/en/invite-after/" target="_blank" rel="noopener" target="_blank" rel="noopener">Open Latest After ↗</a>
    </div>
  </div>

  <div class="wide ba-block">
    <div class="ba-head">
      <span class="ba-title">03 · Interactive Concept Explainer (Transformer Self-Attention)</span>
      <span class="ba-stat">Diagram 937→328px · Copy -73%</span>
    </div>
    <div class="ba-stage" data-ba>
      <img src="/images/blog/miu-artifacts/attention-after.webp?v=tall2" alt="Latest self-attention explainer with immediate interactive arcs" width="1120" height="1232" loading="lazy">
      <div class="ba-before-wrap"><img src="/images/blog/miu-artifacts/attention-before.webp?v=tall2" alt="Initial self-attention explainer with fake macOS dots and pill chips" width="1120" height="1232" loading="lazy"></div>
      <div class="ba-divider"><span class="ba-knob">↔</span></div>
      <span class="ba-tag is-before">BEFORE</span>
      <span class="ba-tag is-after">AFTER · LATEST</span>
      <input class="ba-range" type="range" min="0" max="100" value="48" aria-label="Compare self-attention explainer before and after">
    </div>
    <div class="ba-meta">
      <div><b>Before:</b> Fake macOS traffic-light dots, colorful Q/K/V pills, and a nested lab box bury the first attention arc below a full screen—then plot the same weights three separate times.</div>
      <div><b>Latest After:</b> Clean Distill-style paper surface; click "it" right below the title to watch 63% link to "animal" and 17% to "tired," with matrix math tucked in <code>&lt;details&gt;</code>.</div>
    </div>
    <div class="ba-links">
      <a href="https://miulab.ai/artifacts/demos/en/attention-before/" target="_blank" rel="noopener" target="_blank" rel="noopener">Open Before ↗</a>
      <a href="https://miulab.ai/artifacts/demos/en/attention-after/" target="_blank" rel="noopener" target="_blank" rel="noopener">Open Latest After ↗</a>
    </div>
  </div>

  <div class="wide ba-block">
    <div class="ba-head">
      <span class="ba-title">04 · Financial Sensitivity Sandbox (Single-SKU P&amp;L Model)</span>
      <span class="ba-stat">Chart 535→278px · Height -40%</span>
    </div>
    <div class="ba-stage" data-ba>
      <img src="/images/blog/miu-artifacts/pnl-after.webp?v=tall2" alt="Latest single-SKU P&L sandbox with one-screen slider linkage" width="1120" height="1232" loading="lazy">
      <div class="ba-before-wrap"><img src="/images/blog/miu-artifacts/pnl-before.webp?v=tall2" alt="Initial single-SKU P&L sandbox with duplicated KPI summary boxes" width="1120" height="1232" loading="lazy"></div>
      <div class="ba-divider"><span class="ba-knob">↔</span></div>
      <span class="ba-tag is-before">BEFORE</span>
      <span class="ba-tag is-after">AFTER · LATEST</span>
      <input class="ba-range" type="range" min="0" max="100" value="48" aria-label="Compare single-SKU P&L model before and after">
    </div>
    <div class="ba-meta">
      <div><b>Before:</b> A tall amber summary box repeats the exact four KPIs shown again in cards right below it, pushing the sensitivity heatmap off-screen when you drag sliders.</div>
      <div><b>Latest After:</b> Miu Brand Kit 85/10/5 workspace with zero KPI duplication: all 10 sliders stay pinned on the left while the GMV waterfall and Return × ROI heatmap update live beside them.</div>
    </div>
    <div class="ba-links">
      <a href="https://miulab.ai/artifacts/demos/en/pnl-before/" target="_blank" rel="noopener" target="_blank" rel="noopener">Open Before ↗</a>
      <a href="https://miulab.ai/artifacts/demos/en/pnl-after/" target="_blank" rel="noopener" target="_blank" rel="noopener">Open Latest After ↗</a>
    </div>
  </div>

  <h2 id="method-en">Methodology: turning "taste" into an iterable engineering loop</h2>
  <p>The four comparisons above look like CSS polish on the surface, but what makes every <i>future</i> prompt reliably better is not a prettier template—it is a systematic loop for turning human critiques into reusable references, opt-in primitives, and deterministic checks. Four core principles drive the whole system:</p>

  <!-- METHODOLOGY VISUAL LOOP + 4 PILLARS + DECISION TABLE (EN) -->
  <div class="wide">
    <div class="viz-box">
      <div class="viz-head">
        <span class="viz-title">Fig 2 · The Taste-Compaction Loop: From One-Off Critiques to Reliable Output</span>
        <span class="viz-sub">Never patch a single page with a one-off prompt tweak—classify the root cause, compact it into the system, and regress across real tasks</span>
      </div>
      <svg class="viz-svg" viewBox="0 0 960 255" role="img" aria-label="Taste-compaction engineering loop diagram">
        <defs>
          <marker id="arr-m-en" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
            <path d="M 0 1 L 10 5 L 0 9 z" fill="var(--ink)"/>
          </marker>
          <marker id="arr-mg-en" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
            <path d="M 0 1 L 10 5 L 0 9 z" fill="var(--ink)"/>
          </marker>
        </defs>

        <rect x="14" y="52" width="186" height="92" rx="8" fill="var(--surface-2)" stroke="var(--ink)" stroke-width="1.4"/>
        <text x="28" y="76" font-size="11" font-weight="700" font-family="var(--mono)" fill="var(--ink)">STEP 1 · REAL SUITE</text>
        <text x="28" y="99" font-size="13" font-weight="700" fill="var(--ink)">Run diverse real tasks</text>
        <text x="28" y="120" font-size="11.5" fill="var(--ink-2)">Travel · Buying · Briefs ·</text>
        <text x="28" y="135" font-size="11.5" fill="var(--ink-2)">P&amp;L · Invites · Games (12+)</text>

        <line x1="200" y1="98" x2="230" y2="98" stroke="var(--ink)" stroke-width="1.6" marker-end="url(#arr-m-en)"/>

        <rect x="238" y="52" width="188" height="92" rx="8" fill="var(--surface-2)" stroke="var(--ink)" stroke-width="1.4"/>
        <text x="252" y="76" font-size="11" font-weight="700" font-family="var(--mono)" fill="var(--oat)">STEP 2 · DIAGNOSE</text>
        <text x="252" y="99" font-size="13" font-weight="700" fill="var(--ink)">Critique &amp; split cause</text>
        <text x="252" y="120" font-size="11.5" fill="var(--ink-2)">Separate bad priors from</text>
        <text x="252" y="135" font-size="11.5" fill="var(--ink-2)">missing tools / primitives</text>

        <path d="M 426 82 L 456 82 L 456 48 L 480 48" fill="none" stroke="var(--ink)" stroke-width="1.5" marker-end="url(#arr-m-en)"/>
        <path d="M 426 114 L 456 114 L 456 150 L 480 150" fill="none" stroke="var(--ink)" stroke-width="1.5" marker-end="url(#arr-m-en)"/>

        <rect x="488" y="12" width="234" height="74" rx="8" fill="#142247"/>
        <text x="502" y="34" font-size="10.5" font-weight="700" font-family="var(--mono)" fill="#EAFE67">PATH A · BAD DEFAULT PRIOR</text>
        <text x="502" y="55" font-size="12.5" font-weight="700" fill="#FFFFFF">Compact into Visual Refs</text>
        <text x="502" y="74" font-size="11.5" fill="#E8DCC8">anti-ai-slop · 6 worlds · domain HTML</text>

        <rect x="488" y="112" width="234" height="74" rx="8" fill="var(--surface-2)" stroke="var(--ink)" stroke-width="1.4"/>
        <text x="502" y="134" font-size="10.5" font-weight="700" font-family="var(--mono)" fill="var(--brand)">PATH B · MISSING CAPABILITY</text>
        <text x="502" y="155" font-size="12.5" font-weight="700" fill="var(--ink)">Extract Atomic Primitives</text>
        <text x="502" y="174" font-size="11.5" fill="var(--ink-2)">data-miu-* · miu.js · shrink · engines</text>

        <path d="M 722 48 L 748 48 L 748 84 L 770 84" fill="none" stroke="var(--ink)" stroke-width="1.5" marker-end="url(#arr-mg-en)"/>
        <path d="M 722 150 L 748 150 L 748 112 L 770 112" fill="none" stroke="var(--ink)" stroke-width="1.5" marker-end="url(#arr-mg-en)"/>

        <rect x="778" y="52" width="168" height="92" rx="8" fill="var(--surface-2)" stroke="var(--ink)" stroke-width="1.6"/>
        <text x="792" y="76" font-size="11" font-weight="700" font-family="var(--mono)" fill="var(--ink)">STEP 4 · REGRESS</text>
        <text x="792" y="99" font-size="13" font-weight="700" fill="var(--ink)">Re-run &amp; inspect</text>
        <text x="792" y="120" font-size="11.5" fill="var(--ink-2)">Verify across all 12 tasks</text>
        <text x="792" y="135" font-size="11.5" fill="var(--ink-2)">at mobile &amp; desktop width</text>

        <path d="M 862 144 L 862 224 L 107 224 L 107 152" fill="none" stroke="var(--ink)" stroke-width="1.4" stroke-dasharray="5 3" marker-end="url(#arr-m-en)"/>
        <rect x="286" y="210" width="388" height="26" rx="13" fill="var(--surface)" stroke="var(--line-2)"/>
        <text x="480" y="227" text-anchor="middle" font-size="11.5" font-weight="600" fill="var(--ink)">Each new failure sharpens the skill instead of bloating the prompt</text>
      </svg>

      <div class="method-grid">
        <div class="m-card">
          <span class="m-num">PRINCIPLE 01</span>
          <span class="m-title">Show concrete anti-patterns + physical worlds, not adjectives</span>
          <span class="m-copy">Telling a model to be "tasteful" does almost nothing—its default prior is still a SaaS landing page. Showing rendered bad-vs-good examples alongside six real physical-object surfaces breaks the default on the first shot without collapsing every page into beige minimalism.</span>
        </div>
        <div class="m-card">
          <span class="m-num">PRINCIPLE 02</span>
          <span class="m-title">Principles + atomic primitives + lazy refs—never rigid templates</span>
          <span class="m-copy">Zero references lead to repeated bugs (418 map tiles, broken timezones); rigid page templates make every artifact look stamped from a cookie cutter. Keep a short always-on skill (~70 lines), load domain component HTML on demand, and make runtime hooks 100% opt-in.</span>
        </div>
        <div class="m-card">
          <span class="m-num">PRINCIPLE 03</span>
          <span class="m-title">Iterate against a diverse real-task suite, not in a vacuum</span>
          <span class="m-copy">Good rules come from critiquing real outputs across 12 distinct domains—buying guides, P&amp;L sandboxes, invites, briefs, and mobile games. Every recurring annoyance (laggy highlight annotations, clipped mascots, bloated copy) is folded back into shared infrastructure and regressed across the whole suite.</span>
        </div>
        <div class="m-card">
          <span class="m-num">PRINCIPLE 04</span>
          <span class="m-title">Close the pixel loop and offload mechanical work to tools</span>
          <span class="m-copy">Reading HTML source never catches broken images, narrow-card text clipping, or 15fps mobile WebView stalls. Hand physics to Matter.js, image optimization to <code>miu page shrink</code>, syntax to <code>node --check</code>, and feed real 390px/1100px screenshots back to the model before shipping.</span>
        </div>
      </div>

      <div class="m-table-wrap">
        <table class="m-table">
          <thead>
            <tr>
              <th>Common approach</th>
              <th>Why it breaks down</th>
              <th>What we do instead</th>
            </tr>
          </thead>
          <tbody>
            <tr>
              <td>Adjective-heavy prompts</td>
              <td class="m-bad">Models can't map "clean &amp; modern" to layout decisions—they default to SaaS cards &amp; pills</td>
              <td class="m-good">Provide a rendered bad-vs-good HTML reference plus 6 concrete physical surface palettes</td>
            </tr>
            <tr>
              <td>Hardcoded page templates</td>
              <td class="m-bad">Every output looks identical; forced host footers clash badly with invites and games</td>
              <td class="m-good">Short principles + lazy-loaded domain refs + zero-forced opt-in atomic attributes</td>
            </tr>
            <tr>
              <td>Asking AI to hand-roll all code</td>
              <td class="m-bad">Hand-rolled physics clip, per-frame <code>shadowBlur</code> drops to 15fps, raw 2MB PNGs crawl</td>
              <td class="m-good">Use real engines (Matter.js/Three.js/MapLibre), CLI WebP shrink, and explicit perf redlines</td>
            </tr>
            <tr>
              <td>Shipping from source alone</td>
              <td class="m-bad">Text-only inspection misses 404 images, clipped buttons, and blank WebGL screenshots</td>
              <td class="m-good">Run <code>node --check</code> + mobile/desktop headless screenshots fed back to the model to fix</td>
            </tr>
          </tbody>
        </table>
      </div>
    </div>
  </div>

  <h2 id="pipeline-en">Production &amp; visual self-inspection pipeline</h2>
  <p>Turning those four principles into a concrete runtime flow gives the five-step loop below: <b>pick a physical surface + anti-slop reference → load one domain component on demand → compose opt-in atomic slots → render and inspect real screenshots → shrink &amp; ship</b>.</p>

  <!-- FLOWCHART 1 (EN) -->
  <div class="wide">
    <div class="viz-box">
      <div class="viz-head">
        <span class="viz-title">Fig 3 · Artifact Production &amp; Visual Verification Pipeline</span>
        <span class="viz-sub">Replacing vague prompt adjectives with concrete references, opt-in primitives, and a headless visual loop</span>
      </div>
      <svg class="viz-svg" viewBox="0 0 960 350" role="img" aria-label="Artifact production and visual self-inspection pipeline flowchart">
        <defs>
          <marker id="arr-dark-en" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
            <path d="M 0 1 L 10 5 L 0 9 z" fill="var(--ink)"/>
          </marker>
          <marker id="arr-bad-en" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
            <path d="M 0 1 L 10 5 L 0 9 z" fill="var(--oat)"/>
          </marker>
          <marker id="arr-good-en" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
            <path d="M 0 1 L 10 5 L 0 9 z" fill="var(--ink)"/>
          </marker>
        </defs>

        <text x="12" y="24" font-size="12" font-weight="700" font-family="var(--mono)" fill="var(--oat)">OLD · One-shot prompt + rigid host wrapper (defaults to SaaS slop)</text>
        <g font-size="12">
          <rect x="12" y="36" width="165" height="46" rx="6" fill="var(--bad-bg)" stroke="var(--mute)" stroke-opacity="0.45"/>
          <text x="94" y="64" text-anchor="middle" fill="var(--ink)">Prompt + "good taste"</text>

          <line x1="177" y1="59" x2="225" y2="59" stroke="var(--mute)" stroke-width="1.5" marker-end="url(#arr-bad-en)"/>
          <rect x="232" y="36" width="230" height="46" rx="6" fill="var(--bad-bg)" stroke="var(--mute)" stroke-opacity="0.45"/>
          <text x="347" y="56" text-anchor="middle" font-weight="600" fill="var(--ink)">Blind code-only generation</text>
          <text x="347" y="73" text-anchor="middle" font-size="11" fill="var(--mute)">Nested cards · pills · broken imgs</text>

          <line x1="462" y1="59" x2="510" y2="59" stroke="var(--mute)" stroke-width="1.5" marker-end="url(#arr-bad-en)"/>
          <rect x="517" y="36" width="190" height="46" rx="6" fill="var(--bad-bg)" stroke="var(--mute)" stroke-opacity="0.45"/>
          <text x="612" y="56" text-anchor="middle" font-weight="600" fill="var(--ink)">Forced host footer bar</text>
          <text x="612" y="73" text-anchor="middle" font-size="11" fill="var(--mute)">Clashes with invites &amp; games</text>

          <line x1="707" y1="59" x2="755" y2="59" stroke="var(--mute)" stroke-width="1.5" marker-end="url(#arr-bad-en)"/>
          <rect x="762" y="36" width="186" height="46" rx="6" fill="var(--bad-bg)" stroke="var(--mute)" stroke-opacity="0.45"/>
          <text x="855" y="56" text-anchor="middle" font-weight="600" fill="var(--oat)">Ship without rendering</text>
          <text x="855" y="73" text-anchor="middle" font-size="11" fill="var(--mute)">Human spots bugs manually</text>
        </g>

        <line x1="12" y1="106" x2="948" y2="106" stroke="var(--line)" stroke-dasharray="4 4"/>
        <text x="12" y="132" font-size="12" font-weight="700" font-family="var(--mono)" fill="var(--ink)">NEW · Atomic primitives + design principles + visual verification loop</text>

        <rect x="12" y="148" width="166" height="96" rx="8" fill="var(--surface-2)" stroke="var(--ink)" stroke-width="1.4"/>
        <rect x="22" y="158" width="22" height="18" rx="4" fill="#142247"/>
        <text x="33" y="171" text-anchor="middle" font-size="11" font-weight="700" font-family="var(--mono)" fill="#EAFE67">01</text>
        <text x="50" y="171" font-size="12.5" font-weight="700" fill="var(--ink)">Surface &amp; Anti-Slop</text>
        <text x="22" y="194" font-size="11.5" fill="var(--ink-2)">Read anti-ai-slop.html</text>
        <text x="22" y="211" font-size="11.5" fill="var(--ink-2)">Pick Miu Brand or 5</text>
        <text x="22" y="228" font-size="11.5" fill="var(--ink-2)">physical-object worlds</text>

        <line x1="178" y1="196" x2="202" y2="196" stroke="var(--ink)" stroke-width="1.6" marker-end="url(#arr-dark-en)"/>

        <rect x="210" y="148" width="170" height="96" rx="8" fill="var(--surface-2)" stroke="var(--ink)" stroke-width="1.4"/>
        <rect x="220" y="158" width="22" height="18" rx="4" fill="#142247"/>
        <text x="231" y="171" text-anchor="middle" font-size="11" font-weight="700" font-family="var(--mono)" fill="#EAFE67">02</text>
        <text x="248" y="171" font-size="12.5" font-weight="700" fill="var(--ink)">On-Demand Refs</text>
        <text x="220" y="194" font-size="11.5" fill="var(--ink-2)">Travel → dual-track map</text>
        <text x="220" y="211" font-size="11.5" fill="var(--ink-2)">Brief → multi SVG charts</text>
        <text x="220" y="228" font-size="11.5" fill="var(--ink-2)">Game → physics + 60fps</text>

        <line x1="380" y1="196" x2="404" y2="196" stroke="var(--ink)" stroke-width="1.6" marker-end="url(#arr-dark-en)"/>

        <rect x="412" y="148" width="174" height="96" rx="8" fill="var(--surface-2)" stroke="var(--ink)" stroke-width="1.4"/>
        <rect x="422" y="158" width="22" height="18" rx="4" fill="#142247"/>
        <text x="433" y="171" text-anchor="middle" font-size="11" font-weight="700" font-family="var(--mono)" fill="#EAFE67">03</text>
        <text x="450" y="171" font-size="12.5" font-weight="700" fill="var(--ink)">Opt-In Atomic Slots</text>
        <text x="422" y="194" font-size="11.5" fill="var(--ink-2)">data-miu-mark (live eyes)</text>
        <text x="422" y="211" font-size="11.5" fill="var(--ink-2)">save (long / cards) · qr</text>
        <text x="422" y="228" font-size="11.5" fill="var(--ink-2)">miu.js: send / db / room</text>

        <line x1="586" y1="196" x2="610" y2="196" stroke="var(--ink)" stroke-width="1.6" marker-end="url(#arr-dark-en)"/>

        <rect x="618" y="148" width="178" height="96" rx="8" fill="#142247" stroke="#142247" stroke-width="1.6"/>
        <rect x="628" y="158" width="22" height="18" rx="4" fill="#EAFE67"/>
        <text x="639" y="171" text-anchor="middle" font-size="11" font-weight="700" font-family="var(--mono)" fill="#142247">04</text>
        <text x="656" y="171" font-size="12.5" font-weight="700" fill="#FFFFFF">Visual Self-Check</text>
        <text x="628" y="194" font-size="11.5" fill="#E8DCC8">1. node --check inline JS</text>
        <text x="628" y="211" font-size="11.5" fill="#E8DCC8">2. Shoot 390px &amp; 1100px</text>
        <text x="628" y="228" font-size="11.5" fill="#EAFE67">3. Model inspects pixels</text>

        <line x1="796" y1="196" x2="820" y2="196" stroke="var(--ink)" stroke-width="1.8" marker-end="url(#arr-good-en)"/>

        <rect x="828" y="148" width="120" height="96" rx="8" fill="var(--surface-2)" stroke="var(--ink)" stroke-width="1.5"/>
        <rect x="838" y="158" width="22" height="18" rx="4" fill="#EAFE67"/>
        <text x="849" y="171" text-anchor="middle" font-size="11" font-weight="700" font-family="var(--mono)" fill="#142247">05</text>
        <text x="866" y="171" font-size="12.5" font-weight="700" fill="var(--ink)">Shrink &amp; Ship</text>
        <text x="838" y="195" font-size="11.5" fill="var(--ink-2)">WebP shrink</text>
        <text x="838" y="212" font-size="11.5" fill="var(--ink-2)">Hydrate slots</text>
        <text x="838" y="229" font-size="11.5" fill="var(--ink)" font-weight="600">Publish live URL</text>

        <path d="M 707 244 L 707 298 L 499 298 L 499 252" fill="none" stroke="var(--mute)" stroke-width="1.6" stroke-dasharray="5 3" marker-end="url(#arr-bad-en)"/>
        <rect x="514" y="284" width="180" height="24" rx="12" fill="var(--surface)" stroke="var(--mute)" stroke-opacity="0.5"/>
        <text x="604" y="300" text-anchor="middle" font-size="11.5" font-weight="600" fill="var(--ink)">Broken img / clip / wrap → fix</text>

        <text x="808" y="186" text-anchor="middle" font-size="10.5" font-weight="700" fill="var(--ink)">pass</text>
      </svg>
      <div class="viz-note">Step 04 catches the bugs reading HTML source never will: broken images, clipped narrow-card buttons, peek mascots sliced by <code>overflow:hidden</code>, and black WebGL frames missing <code>preserveDrawingBuffer</code>.</div>
    </div>
  </div>

  <h2>Opt-in atomic primitives + six visual worlds (zero forced wrappers)</h2>
  <p>Early on our share server forced a uniform footer onto every published page, which clashed badly with invitations and games. Moving to <b>opt-in atomic attributes</b> keeps the host completely out of the way: a page with no attributes ships verbatim, while any page that wants live-eye brand marks, long screenshots, or interactive state opts in with a single attribute.</p>

  <!-- ARCHITECTURE DIAGRAM 2 (EN) -->
  <div class="wide">
    <div class="viz-box">
      <div class="viz-head">
        <span class="viz-title">Fig 4 · Zero-Forced Atomic Runtime Layer</span>
        <span class="viz-sub">The page owns 100% of its layout and palette; the runtime hydrates only the hooks it sees</span>
      </div>
      <svg class="viz-svg" viewBox="0 0 960 250" role="img" aria-label="Zero-forced atomic runtime architecture">
        <defs>
          <marker id="arr2-en" viewBox="0 0 10 10" refX="8" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse">
            <path d="M 0 1 L 10 5 L 0 9 z" fill="var(--ink)"/>
          </marker>
        </defs>
        <rect x="220" y="12" width="520" height="44" rx="8" fill="#142247"/>
        <text x="480" y="39" text-anchor="middle" font-size="14" font-weight="700" fill="#FFFFFF">Single HTML / Folder: Owns 100% of Layout, Copy &amp; Visual World</text>

        <path d="M 330 56 L 330 84 L 145 84 L 145 106" fill="none" stroke="var(--mute)" stroke-width="1.5" stroke-dasharray="4 3" marker-end="url(#arr2-en)"/>
        <rect x="20" y="114" width="250" height="114" rx="8" fill="var(--surface-2)" stroke="var(--line-2)" stroke-dasharray="4 3"/>
        <text x="145" y="142" text-anchor="middle" font-size="13" font-weight="700" fill="var(--ink)">No data-miu-* attributes</text>
        <text x="145" y="166" text-anchor="middle" font-size="12" fill="var(--mute)">Published 100% verbatim</text>
        <text x="145" y="186" text-anchor="middle" font-size="12" fill="var(--mute)">No forced footer or logo</text>
        <text x="145" y="206" text-anchor="middle" font-size="12" fill="var(--mute)">Zero injected scripts</text>

        <path d="M 600 56 L 600 84 L 620 84 L 620 106" fill="none" stroke="var(--ink)" stroke-width="1.6" marker-end="url(#arr2-en)"/>
        <text x="630" y="79" font-size="11.5" font-weight="600" fill="var(--ink)">Opt-in atomic hooks (mix &amp; match)</text>

        <rect x="298" y="114" width="206" height="114" rx="8" fill="var(--surface-2)" stroke="var(--ink)" stroke-width="1.2"/>
        <text x="312" y="138" font-size="12.5" font-weight="700" font-family="var(--mono)" fill="var(--ink)">data-miu-mark</text>
        <text x="312" y="160" font-size="12" fill="var(--ink-2)">· icon: corner Miu-F + miulab.ai</text>
        <text x="312" y="180" font-size="12" fill="var(--ink-2)">· bubble: inline green MIU badge</text>
        <text x="312" y="200" font-size="12" fill="var(--ink-2)">· peek: bottom cat + green bubble</text>
        <text x="312" y="218" font-size="11" fill="var(--ink)" font-weight="600">→ Auto cursor/touch eye tracking</text>

        <rect x="518" y="114" width="206" height="114" rx="8" fill="var(--surface-2)" stroke="var(--ink)" stroke-width="1.2"/>
        <text x="532" y="138" font-size="12.5" font-weight="700" font-family="var(--mono)" fill="var(--ink)">save / qr / shrink</text>
        <text x="532" y="160" font-size="12" fill="var(--ink-2)">· data-miu-save="long" PNG</text>
        <text x="532" y="180" font-size="12" fill="var(--ink-2)">· data-miu-save="cards" 3:4 set</text>
        <text x="532" y="200" font-size="12" fill="var(--ink-2)">· data-miu-qr live backlink QR</text>
        <text x="532" y="218" font-size="11" fill="var(--mute)">Auto-hides buttons during capture</text>

        <rect x="738" y="114" width="206" height="114" rx="8" fill="var(--surface-2)" stroke="var(--ink)" stroke-width="1.2"/>
        <text x="752" y="138" font-size="12.5" font-weight="700" font-family="var(--mono)" fill="var(--ink)">miu.js primitives</text>
        <text x="752" y="160" font-size="12" fill="var(--ink-2)">· send: wake agent w/ context</text>
        <text x="752" y="180" font-size="12" fill="var(--ink-2)">· db: zero-login table / scores</text>
        <text x="752" y="200" font-size="12" fill="var(--ink-2)">· room: ephemeral SSE room</text>
        <text x="752" y="218" font-size="11" fill="var(--mute)">Cross-page nickname persistence</text>
      </svg>

      <div class="worlds">
        <div class="world">
          <div class="world-sw" style="background:#F5F6F8;color:#142247;border-bottom:1px solid rgba(20,34,71,.12)">
            <span class="world-name">00 · Miu Brand Light</span>
            <span class="world-dots"><i style="background:#F5F6F8"></i><i style="background:#142247"></i><i style="background:#E8DCC8"></i><i style="background:#EAFE67"></i></span>
          </div>
          <div class="world-desc">85% neutral + 10% Midnight/Oat + 5% Signal lime (always dark text). Everyday tools, guides, polls, sandboxes.</div>
        </div>
        <div class="world">
          <div class="world-sw" style="background:#0B0E14;color:#FFFFFF">
            <span class="world-name">00B · Miu Brand Dark</span>
            <span class="world-dots"><i style="background:#0B0E14"></i><i style="background:#142247"></i><i style="background:#E8DCC8"></i><i style="background:#EAFE67"></i></span>
          </div>
          <div class="world-desc">OLED dark surface with high-contrast Signal metrics for dashboards, leaderboards, and game scorecards.</div>
        </div>
        <div class="world">
          <div class="world-sw" style="background:#111214;color:#F2F0EC">
            <span class="world-name">01 · Darkroom / Film</span>
            <span class="world-dots"><i style="background:#111214"></i><i style="background:#181A1F"></i><i style="background:#E5A14B"></i></span>
          </div>
          <div class="world-desc">Cinema, music, night events, geek tools. Quiet dark stock so photography and warm amber accents carry the frame.</div>
        </div>
        <div class="world">
          <div class="world-sw" style="background:#1A4B8C;color:#F7F3EA">
            <span class="world-name">02 · Dyed Poster Stock</span>
            <span class="world-dots"><i style="background:#1A4B8C"></i><i style="background:#E85D2A"></i><i style="background:#F2C94C"></i></span>
          </div>
          <div class="world-desc">Travel guides, festivals, bold drops. Saturated flat stock keeps pages from collapsing into the same off-white look.</div>
        </div>
        <div class="world">
          <div class="world-sw" style="background:#FFFFFF;color:#0A0A0A;border-bottom:1px solid #D8DEE4">
            <span class="world-name">03 · Cool Swiss Grid</span>
            <span class="world-dots"><i style="background:#FFFFFF"></i><i style="background:#0A0A0A"></i><i style="background:#0F4C81"></i></span>
          </div>
          <div class="world-desc">Founder profiles, technical docs, health logs. Monospace figures, 1px rules, and real verifiable external links.</div>
        </div>
        <div class="world">
          <div class="world-sw" style="background:#FAF7F0;color:#1F1D1A;border-bottom:1px solid #E3DCCF">
            <span class="world-name">04 · Warm Cotton Paper</span>
            <span class="world-dots"><i style="background:#FAF7F0"></i><i style="background:#1E4D3B"></i><i style="background:#B33B24"></i></span>
          </div>
          <div class="world-desc">Industry briefs, Distill explainers, dinner invitations. Typography, whitespace, and multi-chart SVG data lead the page.</div>
        </div>
      </div>
    </div>
  </div>

  <h2 id="latest-en">Mobile performance redlines &amp; playable mini-games</h2>
  <p>Code that feels smooth on a laptop often stutters or stalls inside a mobile WebView. Here are the three concrete mobile bottlenecks we hit and fixed—plus three playable portrait games built with our <code>artifact-game</code> skill:</p>

  <!-- DATA VIZ 2 (EN) -->
  <div class="wide">
    <div class="viz-box">
      <div class="viz-head">
        <span class="viz-title">Fig 5 · Measured Mobile &amp; Interaction Redlines</span>
        <span class="viz-sub">Frame rate, annotation responsiveness, and image payload before vs after</span>
      </div>
      <svg class="viz-svg" viewBox="0 0 960 190" role="img" aria-label="Measured mobile performance improvements">
        <g transform="translate(0,0)">
          <text x="0" y="18" font-size="12.5" font-weight="700" fill="var(--ink)">1. iOS WebView Game FPS</text>
          <text x="0" y="36" font-size="11" fill="var(--mute)">Per-frame shadowBlur/clip vs offscreen cache</text>
          <text x="0" y="68" font-size="12" fill="var(--ink-2)">Before (per-frame filters)</text>
          <rect x="0" y="75" width="68" height="22" rx="3" fill="var(--oat)" opacity="0.65"/>
          <text x="76" y="91" font-size="12" font-weight="700" font-family="var(--mono)" fill="var(--oat)">~15 fps (stutters)</text>
          <text x="0" y="124" font-size="12" fill="var(--ink-2)">After (offscreen drawImage)</text>
          <rect x="0" y="131" width="272" height="22" rx="3" fill="var(--ink)"/>
          <text x="10" y="146" font-size="12" font-weight="700" font-family="var(--mono)" fill="#FFFFFF">60 fps (locked)</text>
        </g>

        <line x1="316" y1="6" x2="316" y2="176" stroke="var(--line)"/>

        <g transform="translate(336,0)">
          <text x="0" y="18" font-size="12.5" font-weight="700" fill="var(--ink)">2. Highlight-to-Annotate Latency</text>
          <text x="0" y="36" font-size="11" fill="var(--mute)">240ms debounce + blocking await vs instant</text>
          <text x="0" y="68" font-size="12" fill="var(--ink-2)">Before (debounce + network wait)</text>
          <rect x="0" y="75" width="272" height="22" rx="3" fill="var(--oat)" opacity="0.65"/>
          <text x="10" y="90" font-size="12" font-weight="700" font-family="var(--mono)" fill="#FFFFFF">~1,140 ms (feels frozen)</text>
          <text x="0" y="124" font-size="12" fill="var(--ink-2)">After (mouseup + sync name)</text>
          <rect x="0" y="131" width="8" height="22" rx="2" fill="var(--ink)"/>
          <text x="16" y="146" font-size="12" font-weight="700" font-family="var(--mono)" fill="var(--ink)">11 ms pill / 1.6 ms sheet</text>
        </g>

        <line x1="652" y1="6" x2="652" y2="176" stroke="var(--line)"/>

        <g transform="translate(672,0)">
          <text x="0" y="18" font-size="12.5" font-weight="700" fill="var(--ink)">3. Per-Photo Mobile Payload</text>
          <text x="0" y="36" font-size="11" fill="var(--mute)">Raw PNG/JPG vs automated WebP shrink</text>
          <text x="0" y="68" font-size="12" fill="var(--ink-2)">Before (raw assets)</text>
          <rect x="0" y="75" width="272" height="22" rx="3" fill="var(--oat)" opacity="0.65"/>
          <text x="10" y="90" font-size="12" font-weight="700" font-family="var(--mono)" fill="#FFFFFF">~1,480 KB / image</text>
          <text x="0" y="124" font-size="12" fill="var(--ink-2)">After (WebP + auto-relinked)</text>
          <rect x="0" y="131" width="16" height="22" rx="2" fill="var(--ink)"/>
          <text x="24" y="146" font-size="12" font-weight="700" font-family="var(--mono)" fill="var(--ink)">~65 KB (-95%)</text>
        </g>
      </svg>
    </div>
  </div>

  <div class="wide games-fig">
    <img src="/images/blog/miu-artifacts/showcase-games.jpg" alt="Three playable mobile portrait games: Merge Cats, Midnight Ramen Stand, and Golden Hour Coastal Run" width="1560" height="960" loading="lazy">
    <div class="games-cap">
      <span>Matter.js for 2D rigid bodies, Three.js for 3D WebGL, Canvas 2D with pre-allocated object pools for high-frequency action—paired with squash-and-stretch springs, 3–5 frames of hitstop, quadratic <code>trauma²</code> screen shake, and a pentatonic Web Audio synth. All three are playable right here:</span>
      <div class="games-links">
        <a href="https://miulab.ai/artifacts/demos/en/games/merge-cats/" target="_blank" rel="noopener" target="_blank" rel="noopener">Play Merge Cats ↗</a>
        <a href="https://miulab.ai/artifacts/demos/en/games/survivor/" target="_blank" rel="noopener" target="_blank" rel="noopener">Play Midnight Ramen Stand ↗</a>
        <a href="https://miulab.ai/artifacts/demos/en/games/coastal-drive/" target="_blank" rel="noopener" target="_blank" rel="noopener">Play Golden Hour Coastal Run ↗</a>
      </div>
    </div>
  </div>

  <h2>Open-source repository</h2>
  <p>Everything independent of our private backend is open-sourced in <b>miu-artifacts</b> (MIT license, zero dependencies, zero build step): two standalone skills (<code>artifact-page</code> and <code>artifact-game</code>) plus 14 browser-ready HTML reference files for Claude Code, Codex, Antigravity, and Cursor.</p>

  <div class="repo">
    <div><b>miulab-ai/miu-artifacts</b> &nbsp; <a href="https://github.com/miulab-ai/miu-artifacts" target="_blank" rel="noopener">github.com/miulab-ai/miu-artifacts ↗</a></div>
<pre><code>npx skills add miulab-ai/miu-artifacts

# Or copy manually
git clone https://github.com/miulab-ai/miu-artifacts.git
cp -R miu-artifacts/skills/artifact-page ~/.agents/skills/
cp -R miu-artifacts/skills/artifact-game ~/.agents/skills/</code></pre>
    <div class="repo-links">
      <a href="https://github.com/miulab-ai/miu-artifacts/blob/main/skills/artifact-page/SKILL.md" target="_blank" rel="noopener">artifact-page/SKILL.md</a>
      <a href="https://github.com/miulab-ai/miu-artifacts/blob/main/skills/artifact-page/references/anti-ai-slop.html" target="_blank" rel="noopener">anti-ai-slop.html</a>
      <a href="https://github.com/miulab-ai/miu-artifacts/blob/main/skills/artifact-game/SKILL.md" target="_blank" rel="noopener">artifact-game/SKILL.md</a>
      <a href="https://github.com/miulab-ai/miu-artifacts/blob/main/skills/artifact-game/references/game-juice.html" target="_blank" rel="noopener">game-juice.html</a>
    </div>
  </div>
</div>
<script>

(function () {
  document.querySelectorAll('[data-ba]').forEach(function (stage) {
    var range = stage.querySelector('.ba-range');
    if (!range) return;
    function sync() { stage.style.setProperty('--pos', range.value + '%'); }
    range.addEventListener('input', sync);
    range.addEventListener('change', sync);
    sync();
  });
})();

</script>
{:/nomarkdown}
{% endraw %}
