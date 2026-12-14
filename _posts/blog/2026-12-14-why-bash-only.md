---
layout: post
title: "Bash Is All You Need"
title_translated: "Bash Is All You Need"
categories: blog
excerpt: "40 real tasks (833 bash calls) and two controlled webpage benchmarks: why splitting out read, write, or edit tools slows a personal agent down."
tags: [AI, personal agent, engineering]
date: 2026-12-14
---
{% raw %}
{::nomarkdown}
<style>
.ml-bash {
  --bg: #FAF8F4;
  --ink: #142247;
  --ink-2: #55607D;
  --mute: #55607D;
  --faint: #8A92A3;
  --line: rgba(20, 34, 71, 0.12);
  --line-2: rgba(20, 34, 71, 0.24);
  --soft: rgba(232, 220, 200, 0.38);
  --c-main: #142247;
  --c-main-ink: #FFFFFF;
  --c-mid: #55607D;
  --c-accent: #8A92A3;
  --c-dim: #E8DCC8;
  --c-warn: repeating-linear-gradient(-45deg, rgba(20, 34, 71, 0.14), rgba(20, 34, 71, 0.14) 5px, rgba(232, 220, 200, 0.55) 5px, rgba(232, 220, 200, 0.55) 10px);
  --c-warn-sw: #142247;
  --spark: #EAFE67;
  --spark-ink: #142247;
  --font: "Outfit", "Noto Sans SC", "PingFang SC", "Hiragino Sans GB", "Microsoft YaHei", system-ui, sans-serif;
  --num: "JetBrains Mono", ui-monospace, Menlo, Consolas, monospace;
  display: flex;
  flex-direction: column;
  gap: 18px;
}
@media (prefers-color-scheme: dark) {
  :root:not([data-theme="light"]) .ml-bash {
    --bg: #142247;
    --ink: #FFFFFF;
    --ink-2: #E8DCC8;
    --mute: rgba(232, 220, 200, 0.78);
    --faint: rgba(232, 220, 200, 0.54);
    --line: rgba(232, 220, 200, 0.16);
    --line-2: rgba(232, 220, 200, 0.32);
    --soft: rgba(232, 220, 200, 0.12);
    --c-main: #FFFFFF;
    --c-main-ink: #142247;
    --c-mid: #E8DCC8;
    --c-accent: rgba(232, 220, 200, 0.52);
    --c-dim: rgba(232, 220, 200, 0.18);
    --c-warn: repeating-linear-gradient(-45deg, rgba(232, 220, 200, 0.28), rgba(232, 220, 200, 0.28) 5px, rgba(255, 255, 255, 0.06) 5px, rgba(255, 255, 255, 0.06) 10px);
    --c-warn-sw: #E8DCC8;
    color-scheme: dark;
  }
}
:root[data-theme="dark"] .ml-bash,
:root[data-shown-theme="dark"] .ml-bash {
  --bg: #142247;
  --ink: #FFFFFF;
  --ink-2: #E8DCC8;
  --mute: rgba(232, 220, 200, 0.78);
  --faint: rgba(232, 220, 200, 0.54);
  --line: rgba(232, 220, 200, 0.16);
  --line-2: rgba(232, 220, 200, 0.32);
  --soft: rgba(232, 220, 200, 0.12);
  --c-main: #FFFFFF;
  --c-main-ink: #142247;
  --c-mid: #E8DCC8;
  --c-accent: rgba(232, 220, 200, 0.52);
  --c-dim: rgba(232, 220, 200, 0.18);
  --c-warn: repeating-linear-gradient(-45deg, rgba(232, 220, 200, 0.28), rgba(232, 220, 200, 0.28) 5px, rgba(255, 255, 255, 0.06) 5px, rgba(255, 255, 255, 0.06) 10px);
  --c-warn-sw: #E8DCC8;
}

.ml-bash * { box-sizing: border-box; min-width: 0; }
.ml-bash .ml-origin { font-size: 13.5px; color: var(--mute); margin: -6px 0 2px; }
.ml-bash a { color: inherit; text-decoration: none; border-bottom: 1px solid var(--line-2); overflow-wrap: anywhere; }
.ml-bash a:hover { border-color: var(--ink); }
.ml-bash h2 { font-size: 19px; line-height: 1.38; font-weight: 600; margin: 28px 0 0; padding-top: 20px; border-top: 1px solid var(--ink); text-wrap: balance; }
.ml-bash p { margin: 0; color: var(--ink); }
.ml-bash p b { font-weight: 600; }
.ml-bash .stand { font-size: 16.5px; color: var(--ink-2); }
.ml-bash .verdict { border-left: 2.5px solid var(--ink); padding: 2px 0 2px 16px; font-size: 15.5px; color: var(--ink); }
.ml-bash code { font-family: var(--num); font-size: .86em; background: var(--soft); padding: 1px 5px; border-radius: 3px; }

/* KPI strip */
.ml-bash .kpis { display: grid; grid-template-columns: repeat(4, minmax(0, 1fr)); gap: 14px; padding: 14px 0; border-top: 1px solid var(--line); border-bottom: 1px solid var(--line); }
.ml-bash .kpi b { display: block; font: 600 22px/1.15 var(--num); font-variant-numeric: tabular-nums; color: var(--ink); }
.ml-bash .kpi span { display: block; margin-top: 4px; font-size: 12.5px; line-height: 1.4; color: var(--mute); }

/* Editorial chart block */
.ml-bash figure.fig { margin: 4px 0; padding: 16px 0; border-top: 1px solid var(--line); border-bottom: 1px solid var(--line); }
.ml-bash .fig-head { display: flex; flex-wrap: wrap; justify-content: space-between; align-items: baseline; gap: 4px 12px; margin-bottom: 12px; }
.ml-bash .fig-title { font-size: 14px; font-weight: 600; color: var(--ink); margin: 0; }
.ml-bash .fig-sub { font: 400 12.5px/1.3 var(--num); color: var(--mute); }
.ml-bash .fig-cap { margin: 11px 0 0; font-size: 13px; line-height: 1.5; color: var(--mute); }

/* Chart 1: Segmented composition bar */
.ml-bash .seg-track { display: flex; width: 100%; height: 22px; border-radius: 2px; overflow: hidden; gap: 2px; }
.ml-bash .seg { height: 100%; }
.ml-bash .seg-legend { display: grid; grid-template-columns: repeat(4, minmax(0, 1fr)); gap: 10px 12px; margin-top: 12px; }
.ml-bash .seg-item { display: flex; flex-direction: column; gap: 2px; }
.ml-bash .seg-top { display: flex; align-items: center; gap: 6px; font-size: 13px; font-weight: 600; color: var(--ink); }
.ml-bash .seg-num { font: 400 12.5px/1.3 var(--num); color: var(--mute); padding-left: 16px; font-variant-numeric: tabular-nums; }

/* Chart 2: Stacked proportion bars */
.ml-bash .bars { display: flex; flex-direction: column; gap: 13px; }
.ml-bash .bar-row { display: flex; flex-direction: column; gap: 5px; }
.ml-bash .bar-head { display: flex; flex-wrap: wrap; justify-content: space-between; align-items: baseline; gap: 2px 12px; font-size: 13.5px; }
.ml-bash .bar-head strong { font-weight: 600; color: var(--ink); }
.ml-bash .bar-head span { font: 400 12.5px/1.3 var(--num); color: var(--mute); font-variant-numeric: tabular-nums; }
.ml-bash .bar-track { display: flex; width: 100%; height: 14px; background: var(--c-dim); border-radius: 2px; overflow: hidden; gap: 1.5px; }
.ml-bash .bar-seg { height: 100%; }
.ml-bash .legend { display: flex; flex-wrap: wrap; gap: 8px 18px; margin-top: 12px; font-size: 12.5px; color: var(--mute); }
.ml-bash .leg { display: inline-flex; align-items: center; gap: 6px; }
.ml-bash .sw { width: 10px; height: 10px; border-radius: 2px; flex: none; display: inline-block; }
.ml-bash .sw-hatch { background: var(--c-warn); border: 1px solid var(--line-2); }

/* Chart 3: Proportional Gantt timeline */
.ml-bash .gantt { display: flex; flex-direction: column; gap: 16px; }
.ml-bash .g-lane { display: flex; flex-direction: column; gap: 6px; }
.ml-bash .g-head { display: flex; flex-wrap: wrap; justify-content: space-between; align-items: center; gap: 4px 12px; font-size: 13.5px; font-weight: 600; color: var(--ink); }
.ml-bash .g-tag { font: 600 12px/1.2 var(--num); }
.ml-bash .g-tag.ok { background: var(--spark); color: var(--spark-ink); padding: 3px 9px; border-radius: 999px; }
.ml-bash .g-tag.no { color: var(--mute); }
.ml-bash .g-track { display: flex; align-items: stretch; width: 100%; height: 30px; background: var(--soft); border-radius: 3px; overflow: hidden; }
.ml-bash .g-blk { display: flex; align-items: center; justify-content: center; font: 500 11.5px/1 var(--num); white-space: nowrap; overflow: hidden; text-overflow: ellipsis; padding: 0 6px; }
.ml-bash .g-llm { background: var(--c-main); color: var(--c-main-ink); }
.ml-bash .g-llm-2 { background: var(--c-warn); color: var(--ink); border-left: 1px solid var(--line-2); border-right: 1px solid var(--line-2); font-weight: 600; }
.ml-bash .g-exec { background: var(--spark); color: var(--spark-ink); min-width: 36px; padding: 0 5px; font-weight: 600; }
.ml-bash .g-tiny { background: var(--c-mid); min-width: 4px; padding: 0; }
.ml-bash .g-scale { display: flex; justify-content: space-between; font: 400 11.5px/1 var(--num); color: var(--faint); margin-top: 6px; padding-top: 6px; border-top: 1px solid var(--line); }

/* Chart 4: Paired benchmark bars */
.ml-bash .bench { display: flex; flex-direction: column; gap: 16px; }
.ml-bash .b-group { display: flex; flex-direction: column; gap: 6px; }
.ml-bash .b-name { font-size: 13.5px; font-weight: 600; color: var(--ink); }
.ml-bash .b-row { display: grid; grid-template-columns: 76px minmax(0, 1fr) 128px; gap: 10px; align-items: center; }
.ml-bash .b-lbl { font: 500 12.5px/1.2 var(--num); color: var(--mute); }
.ml-bash .b-track { display: flex; width: 100%; height: 14px; background: var(--soft); border-radius: 2px; overflow: hidden; gap: 1.5px; }
.ml-bash .b-val { font: 500 12.5px/1.2 var(--num); color: var(--ink); text-align: right; font-variant-numeric: tabular-nums; white-space: nowrap; }
.ml-bash .b-note { font: 600 11.5px/1.3 var(--num); color: var(--ink); padding-left: 86px; }
.ml-bash .b-note span { background: var(--spark); color: var(--spark-ink); padding: 1px 7px; border-radius: 3px; }

/* Fig 5: Cross-agent stacked comparison */
.ml-bash .agent-rows { display: flex; flex-direction: column; gap: 13px; }
.ml-bash .a-row { display: flex; flex-direction: column; gap: 5px; }
.ml-bash .a-head { display: flex; flex-wrap: wrap; justify-content: space-between; align-items: baseline; gap: 2px 12px; font-size: 13.5px; }
.ml-bash .a-head strong { font-weight: 600; color: var(--ink); }
.ml-bash .a-head span { font: 400 12.5px/1.3 var(--num); color: var(--mute); font-variant-numeric: tabular-nums; }
.ml-bash .a-track { display: flex; width: 100%; height: 16px; border-radius: 2px; overflow: hidden; gap: 1.5px; background: var(--soft); }
.ml-bash .pat-grid { display: grid; grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 12px; margin-top: 14px; padding-top: 12px; border-top: 1px dashed var(--line); }
.ml-bash .pat-card { display: flex; flex-direction: column; gap: 3px; }
.ml-bash .pat-card b { font: 600 13.5px/1.35 var(--font); color: var(--ink); }
.ml-bash .pat-card span { font-size: 12.5px; line-height: 1.5; color: var(--mute); }

/* Compact table */
.ml-bash .tbl-wrap { width: 100%; overflow-x: auto; }
.ml-bash table.cmp { display: table; width: 100%; border-collapse: collapse; font-size: 14px; line-height: 1.55; margin: 0; }
.ml-bash table.cmp th, .ml-bash table.cmp td { text-align: left; vertical-align: top; padding: 9px 12px 9px 0; border-bottom: 1px solid var(--line); }
.ml-bash table.cmp th { font-weight: 600; color: var(--ink); border-bottom-color: var(--ink); }
.ml-bash table.cmp td:first-child { font-weight: 600; color: var(--ink); width: 20%; }
.ml-bash table.cmp td { color: var(--ink-2); }

@media (max-width: 640px) {
  .ml-bash .kpis { grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 12px; }
  .ml-bash .seg-legend { grid-template-columns: repeat(2, minmax(0, 1fr)); }
  .ml-bash .b-row { grid-template-columns: 76px minmax(0, 1fr) 108px; gap: 8px; }
  .ml-bash .b-note { padding-left: 0; }
  .ml-bash .pat-grid { grid-template-columns: 1fr; }
}
</style>
<div class="ml-bash">
  <p class="ml-origin">Originally published on <a href="https://miulab.ai/blog/why-bash-only/">Miu Lab</a>.</p>

  <p class="stand">Coding agents almost always ship <code>read_file</code>, <code>write_file</code>, <code>edit_file</code>, or <code>apply_patch</code>. Miu only gives its worker <code>bash</code> (with inline image <code>view</code>), <code>view_image</code>, and <code>request_human</code>. Should we add dedicated file tools?</p>

  <div class="verdict"><b>No.</b> Across 40 real tasks (833 <code>bash</code> calls) and two controlled webpage benchmarks, splitting out file tools <b>does not speed up a personal agent—it breaks single-turn batching and adds latency</b>.</div>

  <h2>1. In-place edits are 10.3% of calls; full rewrites are zero</h2>
  <p>Following our <a href="/blog/principles/">design principles</a>, we check production traces before adding tools. Here is every <code>bash</code> call across 40 consecutive real tasks:</p>

  <div class="kpis" aria-label="40-task summary">
    <div class="kpi"><b>833</b><span>total bash calls (40 tasks)</span></div>
    <div class="kpi"><b>10.3%</b><span>in-place edits (86 calls)</span></div>
    <div class="kpi"><b>0</b><span>full rewrites &gt; 3 KB</span></div>
    <div class="kpi"><b>0.36%</b><span>shell syntax errors (3 calls)</span></div>
  </div>

  <figure class="fig">
    <div class="fig-head">
      <p class="fig-title">Fig 1 · Breakdown of 833 production bash calls</p>
      <span class="fig-sub">n = 833 (40 consecutive tasks)</span>
    </div>
    <div class="seg-track" role="img" aria-label="Other commands 43.2%, Writes 23.3%, Reads 23.2%, Edits 10.3%">
      <div class="seg" style="width:43.2%;background:var(--c-dim)"></div>
      <div class="seg" style="width:23.3%;background:var(--c-mid)"></div>
      <div class="seg" style="width:23.2%;background:var(--c-main)"></div>
      <div class="seg" style="width:10.3%;background:var(--spark)"></div>
    </div>
    <div class="seg-legend">
      <div class="seg-item"><span class="seg-top"><i class="sw" style="background:var(--c-dim)"></i>Other CLI</span><span class="seg-num">360 · 43.2%</span></div>
      <div class="seg-item"><span class="seg-top"><i class="sw" style="background:var(--c-mid)"></i>New / Write</span><span class="seg-num">194 · 23.3%</span></div>
      <div class="seg-item"><span class="seg-top"><i class="sw" style="background:var(--c-main)"></i>Read-only</span><span class="seg-num">193 · 23.2%</span></div>
      <div class="seg-item"><span class="seg-top"><i class="sw" style="background:var(--spark);border:1px solid var(--line-2)"></i>In-place edit</span><span class="seg-num">86 · 10.3%</span></div>
    </div>
    <figcaption class="fig-cap">Large writes only create new files or append sections. Small edits already use short Python or <code>sed</code> snippets—no wasted rewrite tokens to recover.</figcaption>
  </figure>

  <h2>2. 82%–95% of file ops already batch inside one bash call</h2>
  <p>End-to-end speed is governed by <b>model turns</b>, not disk I/O. In production, file operations almost never happen alone:</p>

  <figure class="fig">
    <div class="fig-head">
      <p class="fig-title">Fig 2 · Batched in one bash call vs. isolated file call</p>
      <span class="fig-sub">same 40 real tasks</span>
    </div>
    <div class="bars">
      <div class="bar-row">
        <div class="bar-head"><strong>Reads (193)</strong><span>92.2% multi-step batched · 7.8% single file</span></div>
        <div class="bar-track"><div class="bar-seg" style="width:92.2%;background:var(--c-main)"></div></div>
      </div>
      <div class="bar-row">
        <div class="bar-head"><strong>Writes (194)</strong><span>82.5% multi-file or chained check · 17.5% write only</span></div>
        <div class="bar-track"><div class="bar-seg" style="width:82.5%;background:var(--c-main)"></div></div>
      </div>
      <div class="bar-row">
        <div class="bar-head"><strong>Edits (86)</strong><span>45.3% patch+render+view · 50.0% patch+check · 4.7% edit only</span></div>
        <div class="bar-track">
          <div class="bar-seg" style="width:45.3%;background:var(--c-mid)"></div>
          <div class="bar-seg" style="width:50.0%;background:var(--c-main)"></div>
        </div>
      </div>
    </div>
    <div class="legend">
      <span class="leg"><i class="sw" style="background:var(--c-mid)"></i>Patch + render + inline <code>view</code> (39 calls)</span>
      <span class="leg"><i class="sw" style="background:var(--c-main)"></i>Batched in one bash turn</span>
      <span class="leg"><i class="sw" style="background:var(--c-dim)"></i>Isolated single-file call</span>
    </div>
  </figure>

  <h2>3. Separate edit tools add a full reasoning round-trip</h2>
  <p>A local patch takes tens of milliseconds; an extra reasoning turn takes 15–30 seconds. A standalone <code>edit_file</code> tool cannot chain dependent checks or screenshots in the same turn:</p>

  <figure class="fig">
    <div class="fig-head">
      <p class="fig-title">Fig 3 · One webpage polish cycle (time to scale)</p>
      <span class="fig-sub">typical frontier reasoning turn</span>
    </div>
    <div class="gantt">
      <div class="g-lane">
        <div class="g-head"><span>Bash only (patch + check + render + view)</span><span class="g-tag ok">~20s · 1 turn</span></div>
        <div class="g-track">
          <div class="g-blk g-llm" style="width:45%">LLM think ~18s</div>
          <div class="g-blk g-exec" style="width:5%">1.8s</div>
        </div>
      </div>
      <div class="g-lane">
        <div class="g-head"><span>Split edit_file + bash</span><span class="g-tag no">~34s · 2 turns</span></div>
        <div class="g-track">
          <div class="g-blk g-llm" style="width:35%">LLM #1 ~14s</div>
          <div class="g-blk g-tiny" style="width:0.5%" title="edit 0.05s"></div>
          <div class="g-blk g-llm-2" style="width:45%">+1 LLM turn ~18s</div>
          <div class="g-blk g-exec" style="width:5%">1.8s</div>
        </div>
      </div>
    </div>
    <div class="g-scale"><span>0s</span><span>10s</span><span>20s</span><span>30s</span><span>40s</span></div>
    <figcaption class="fig-cap">Local execution is a hairline sliver; the extra LLM round-trip dominates wall-clock time.</figcaption>
  </figure>

  <h2>4. Controlled benchmark: Codex CLI called apply_patch 0 times</h2>
  <p>Codex CLI doesn't even ship <code>read_file</code> or <code>write_file</code>—only <code>exec</code> (shell) and <code>apply_patch</code>. Across all 12 webpage tasks (303 tool calls), the model chose <code>apply_patch</code> <b>0 times</b>, doing every read, write, and edit in the shell (<code>cat &gt;</code>, short Python <code>.replace()</code>, <code>sed -i</code>).</p>

  <figure class="fig">
    <div class="fig-head">
      <p class="fig-title">Fig 4 · Same model on two webpage benchmarks</p>
      <span class="fig-sub">seconds (lower is faster)</span>
    </div>
    <div class="bench">
      <div class="b-group">
        <div class="b-name">Task A · Financial Sandbox</div>
        <div class="b-row">
          <span class="b-lbl">Codex CLI</span>
          <div class="b-track"><div class="bar-seg" style="width:59.6%;background:var(--c-mid)"></div></div>
          <span class="b-val">502s · 12 turns</span>
        </div>
        <div class="b-note"><span>apply_patch calls: 0</span></div>
        <div class="b-row">
          <span class="b-lbl">Miu</span>
          <div class="b-track">
            <div class="bar-seg" style="width:75.5%;background:var(--c-main)"></div>
            <div class="bar-seg" style="width:22.7%;background:var(--c-dim)"></div>
          </div>
          <span class="b-val">827s · 18 turns</span>
        </div>
      </div>
      <div class="b-group">
        <div class="b-name">Task B · Founder Profile Card</div>
        <div class="b-row">
          <span class="b-lbl">Codex CLI</span>
          <div class="b-track"><div class="bar-seg" style="width:70.3%;background:var(--c-mid)"></div></div>
          <span class="b-val">592s · 16 turns</span>
        </div>
        <div class="b-note"><span>apply_patch calls: 0</span></div>
        <div class="b-row">
          <span class="b-lbl">Miu</span>
          <div class="b-track">
            <div class="bar-seg" style="width:77.3%;background:var(--c-main)"></div>
            <div class="bar-seg" style="width:22.7%;background:var(--c-dim)"></div>
          </div>
          <span class="b-val">842s · 23 turns</span>
        </div>
      </div>
    </div>
    <div class="legend">
      <span class="leg"><i class="sw" style="background:var(--c-mid)"></i>Codex CLI total (shell only)</span>
      <span class="leg"><i class="sw" style="background:var(--c-main)"></i>Miu model time</span>
      <span class="leg"><i class="sw" style="background:var(--c-dim)"></i>Miu tool time</span>
    </div>
    <figcaption class="fig-cap">Miu's extra 6–7 turns came from reading skills, checks, publishing, and live re-verification—not missing an edit tool.</figcaption>
  </figure>

  <h2>5. When coding agents actually use file tools (50,818 calls)</h2>
  <p>Auditing 30 recent Claude Code sessions (32,045 calls) and 30 Antigravity sessions (18,470 calls) alongside Codex CLI (303 calls) shows exactly where file tools earn their keep:</p>

  <figure class="fig">
    <div class="fig-head">
      <p class="fig-title">Fig 5 · Real tool mix across three coding agents (50,818 calls)</p>
      <span class="fig-sub">text-only file tools vs. image/PDF reads vs. shell</span>
    </div>
    <div class="agent-rows">
      <div class="a-row">
        <div class="a-head"><strong>Antigravity (18,470)</strong><span>text read/write/edit 35.7% · img/PDF 4.8% · shell 34.7%</span></div>
        <div class="a-track" role="img" aria-label="Antigravity: text file tools 35.7%, image/PDF 4.8%, shell 34.7%, other 24.8%">
          <div class="bar-seg" style="width:35.7%;background:var(--c-mid)"></div>
          <div class="bar-seg" style="width:4.8%;background:var(--spark)"></div>
          <div class="bar-seg" style="width:34.7%;background:var(--c-main)"></div>
          <div class="bar-seg" style="width:24.8%;background:var(--c-dim)"></div>
        </div>
      </div>
      <div class="a-row">
        <div class="a-head"><strong>Claude Code (32,045)</strong><span>text read/write/edit 6.7% · img/PDF 1.9% · shell 65.6%</span></div>
        <div class="a-track" role="img" aria-label="Claude Code: text file tools 6.7%, image/PDF 1.9%, shell 65.6%, other 25.8%">
          <div class="bar-seg" style="width:6.7%;background:var(--c-mid)"></div>
          <div class="bar-seg" style="width:1.9%;background:var(--spark)"></div>
          <div class="bar-seg" style="width:65.6%;background:var(--c-main)"></div>
          <div class="bar-seg" style="width:25.8%;background:var(--c-dim)"></div>
        </div>
      </div>
      <div class="a-row">
        <div class="a-head"><strong>Codex CLI (12 tasks · 303)</strong><span>no read/write; apply_patch 0% · shell 100%</span></div>
        <div class="a-track" role="img" aria-label="Codex CLI: shell 100%">
          <div class="bar-seg" style="width:100%;background:var(--c-main)"></div>
        </div>
      </div>
    </div>
    <div class="legend">
      <span class="leg"><i class="sw" style="background:var(--c-mid)"></i>Text Read/Write/Edit</span>
      <span class="leg"><i class="sw" style="background:var(--spark);border:1px solid var(--line-2)"></i>Image/PDF via Read</span>
      <span class="leg"><i class="sw" style="background:var(--c-main)"></i>Shell (Bash / run_command / exec)</span>
      <span class="leg"><i class="sw" style="background:var(--c-dim)"></i>Other (plan, search, browser)</span>
    </div>
    <div class="pat-grid">
      <div class="pat-card">
        <b>When file tools win (surgical text edits)</b>
        <span>Two narrow cases: editing existing repo source (43.2% of Antigravity <code>edit_file</code>) and long prose/Markdown docs (81.9% of Claude Code <code>Edit</code>, avoiding shell quoting). Notably, 55.9% of Claude Code <code>Read</code> calls are actually viewing images or PDFs.</span>
      </div>
      <div class="pat-card">
        <b>When shell takes over (everything else)</b>
        <span>Cross-file search (<code>rg</code>/<code>find</code>), tests, rendering, <code>git</code>, and SSH all drop straight back to shell. Miu already handles images via <code>bash.view</code> and PDFs via <code>miu read</code>, keeping multimodal reads in the same CLI loop.</span>
      </div>
    </div>
  </figure>

  <div class="tbl-wrap">
    <table class="cmp">
      <thead>
        <tr><th>Dimension</th><th>Coding IDE Agent</th><th>Personal Agent (Miu)</th></tr>
      </thead>
      <tbody>
        <tr><td>Primary role</td><td>Inline diffs, separate read/write approvals, LSP</td><td>Headless runs; user sees final deliverable</td></tr>
        <tr><td>Core workload</td><td>Surgical edits across large existing repos</td><td>Research, phone/browser, notes, standalone artifacts</td></tr>
        <tr><td>Security</td><td>Tool allowlists (allow read, prompt write/shell)</td><td>Single OS sandbox (<code>sandbox-exec</code> / dual-UID)</td></tr>
        <tr><td>Portability</td><td>Often tuned to one family's diff format</td><td>Swaps frontier models freely; all speak <code>bash</code></td></tr>
      </tbody>
    </table>
  </div>

  <p>Adding app-layer file tools duplicates symlink/write guards and pads every non-file task's prompt prefix. <b>“Bash Is All You Need” may sound like a cliché, but the traces back it up: splitting out <code>read</code>, <code>write</code>, and <code>edit</code> serves an IDE's UI and approval prompts for humans—not the model's speed or capability.</b></p>
</div>
{:/nomarkdown}
{% endraw %}
