---
layout: post
title: "Why Our Personal Agent Uses Bash Instead of Read / Write / Edit"
title_translated: "为什么我们的 Personal Agent 只给 bash，不拆 read / write / edit"
categories: blog
excerpt: "Production trace data from 40 real tasks (885 bash calls) showing why splitting out read, write, edit, or apply_patch tools makes a personal agent slower, not faster."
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
  --card: #FFFFFF;
  --bar-a: #142247;
  --bar-b: #E8DCC8;
  --spark: #EAFE67;
  --spark-ink: #142247;
  --font: "Outfit", "Noto Sans SC", "PingFang SC", "Hiragino Sans GB", "Microsoft YaHei", system-ui, sans-serif;
  --num: "JetBrains Mono", ui-monospace, Menlo, Consolas, monospace;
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
    --card: rgba(255, 255, 255, 0.06);
    --bar-a: #E8DCC8;
    --bar-b: rgba(232, 220, 200, 0.18);
    --spark: #EAFE67;
    --spark-ink: #142247;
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
  --card: rgba(255, 255, 255, 0.06);
  --bar-a: #E8DCC8;
  --bar-b: rgba(232, 220, 200, 0.18);
  --spark: #EAFE67;
  --spark-ink: #142247;
}
.ml-bash a { color: inherit; text-decoration: none; border-bottom: 1px solid var(--mute); overflow-wrap: anywhere; }
.ml-bash a:hover { border-color: var(--ink); }
.ml-bash { flex-direction: column; gap: 20px; }
.ml-bash .title { font-size: 28px; line-height: 1.3; font-weight: 600; margin: 0; letter-spacing: -.015em; text-wrap: balance; }
.ml-bash .meta { color: var(--mute); font-size: 14px; margin: -12px 0 6px; font-family: var(--num); }
.ml-bash h2 { font-size: 20px; line-height: 1.4; font-weight: 600; margin: 34px 0 0; padding-top: 22px; border-top: 1px solid var(--ink); text-wrap: balance; }
.ml-bash p { margin: 0; color: var(--ink); }
.ml-bash p b { font-weight: 600; }
.ml-bash .stand { font-size: 16.5px; color: var(--ink); }
.ml-bash .tldr { border-left: 2px solid var(--ink); padding: 2px 0 2px 18px; display: flex; flex-direction: column; gap: 8px; font-size: 15px; color: var(--ink-2); }
.ml-bash .tldr b { color: var(--ink); }
.ml-bash code { font-family: var(--num); font-size: .87em; background: var(--soft); padding: 1px 5px; border-radius: 3px; }
.ml-bash .kpis { display: grid;
  grid-template-columns: repeat(4, minmax(0, 1fr));
  gap: 16px;
  margin: 6px 0;
  padding: 16px 0;
  border-top: 1px solid var(--line);
  border-bottom: 1px solid var(--line); }
.ml-bash .kpi b { display: block;
  font: 600 22px/1.2 var(--num);
  font-variant-numeric: tabular-nums;
  color: var(--ink); }
.ml-bash .kpi span { display: block;
  margin-top: 5px;
  font-size: 13px;
  line-height: 1.45;
  color: var(--mute); }
.ml-bash figure.fig { margin: 6px 0;
  padding: 18px 0;
  border-top: 1px solid var(--line);
  border-bottom: 1px solid var(--line); }
.ml-bash .fig-title { font-size: 14px;
  font-weight: 600;
  color: var(--ink);
  margin: 0 0 14px; }
.ml-bash .fig-cap { margin: 12px 0 0;
  font-size: 13px;
  line-height: 1.55;
  color: var(--mute); }
.ml-bash .bars { display: flex; flex-direction: column; gap: 14px; }
.ml-bash .bar-row { display: flex; flex-direction: column; gap: 5px; }
.ml-bash .bar-head { display: flex;
  flex-wrap: wrap;
  justify-content: space-between;
  align-items: baseline;
  gap: 4px 12px;
  font-size: 13.5px; }
.ml-bash .bar-head strong { font-weight: 600; color: var(--ink); }
.ml-bash .bar-head span { font-family: var(--num); font-size: 13px; color: var(--mute); font-variant-numeric: tabular-nums; }
.ml-bash .bar-track { display: flex;
  width: 100%;
  height: 12px;
  background: var(--bar-b);
  border-radius: 2px;
  overflow: hidden; }
.ml-bash .bar-fill { height: 100%; background: var(--bar-a); }
.ml-bash .bar-legend { display: flex;
  flex-wrap: wrap;
  gap: 8px 20px;
  margin-top: 12px;
  font-size: 13px;
  color: var(--mute); }
.ml-bash .leg-item { display: inline-flex; align-items: center; gap: 7px; }
.ml-bash .leg-sw { width: 10px; height: 10px; border-radius: 2px; flex: none; }
.ml-bash .flow-svg { display: block; width: 100%; height: auto; }
.ml-bash .tbl-wrap { overflow-x: auto; margin: 4px 0; }
.ml-bash table.cmp { width: 100%;
  border-collapse: collapse;
  font-size: 14.5px;
  line-height: 1.6; }
.ml-bash table.cmp th, .ml-bash table.cmp td { text-align: left;
  vertical-align: top;
  padding: 10px 12px 10px 0;
  border-bottom: 1px solid var(--line); }
.ml-bash table.cmp th { font-weight: 600;
  color: var(--ink);
  border-bottom-color: var(--ink);
  white-space: nowrap; }
.ml-bash table.cmp td:first-child { font-weight: 600; color: var(--ink); white-space: nowrap; }
.ml-bash table.cmp td { color: var(--ink-2); }
@media (max-width: 640px) {
.ml-bash .title { font-size: 24px; }
.ml-bash .kpis { grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 14px 12px; }
}

.ml-bash { display: flex; flex-direction: column; gap: 20px; }
.ml-bash h2 { margin: 34px 0 0; padding-top: 22px; border-top: 1px solid var(--ink); font-size: 20px; }
.ml-bash p { margin: 0; }
.ml-bash table.cmp { display: table; width: 100%; margin: 0; }
.ml-bash .ml-origin { font-size: 13.5px; color: var(--mute); margin: -6px 0 4px; }

</style>
<div class="ml-bash">
<p class="ml-origin">Originally published on <a href="https://miulab.ai/blog/why-bash-only/">Miu Lab</a>.</p>
<p class="stand">While evaluating webpage generation speed, a classic harness question came up: almost every coding agent (Claude Code, Cursor, Codex CLI) ships dedicated <code>read_file</code>, <code>write_file</code>, <code>edit_file</code>, or <code>apply_patch</code> tools. Miu's worker only has <code>bash</code> (with an inline <code>view</code> option for images), <code>view_image</code>, and <code>request_human</code>. Should we add dedicated file tools? Would they make the agent faster or more reliable?</p>

  <div class="tldr">
    <p><b>Short answer: no—not right now.</b> After auditing 40 consecutive real production tasks (885 <code>bash</code> calls) alongside controlled webpage runs on the same frontier model, splitting out <code>read</code>, <code>write</code>, or <code>edit</code> <b>would not make a personal agent faster, and would likely slow it down</b>.</p>
  </div>

  <h2>Start from production traces, not intuition</h2>
  <p>One of our <a href="/blog/principles/">design principles</a> is simple: decide whether an action deserves its own tool by reading production traces, not by guessing. We pulled 40 consecutive real tasks from Miu (885 <code>bash</code> calls across webpage builds, research, phone and browser work, and document synthesis) and compared them against controlled webpage tasks (a financial sandbox and a founder profile card) run with the same frontier reasoning model under Codex CLI.</p>

  <div class="kpis" aria-label="40-task production trace summary">
    <div class="kpi"><b>885</b><span>bash calls across 40 real tasks</span></div>
    <div class="kpi"><b>9.8%</b><span>in-place file edits (83 calls)</span></div>
    <div class="kpi"><b>0</b><span>full rewrites of files &gt; 3 KB</span></div>
    <div class="kpi"><b>0.12%</b><span>shell edit syntax failures (1 call)</span></div>
  </div>

  <p>Those four numbers settle two common fears. First, targeted in-place editing is less than a tenth of what a personal agent actually does. Second, using <code>bash</code> is not causing edit failures or wasteful rewrites. Across 885 calls, only one edit failed due to shell syntax (omitting the empty backup suffix on macOS BSD <code>sed -i</code>). Full-file rewrites over 3 KB happened zero times: every large write created a new file or appended a new section, and whenever the model needed a small change, it already wrote a few lines of Python or <code>sed</code>.</p>

  <p>The Codex CLI comparison confirmed the same thing. Running the exact same model on both webpage tasks, Codex CLI had native <code>apply_patch</code> available—and the model called it <b>zero times</b>, doing everything through the shell anyway. The extra wall-clock time on Miu came from additional skill-reading, verification, publishing, and live re-check turns, not from missing a patch tool.</p>

  <h2>Would dedicated file tools make it faster? Likely the opposite</h2>
  <p>The usual speed argument for <code>edit_file</code> or <code>apply_patch</code> is avoiding the output tokens of rewriting a whole file. Because full rewrites are already zero—and creating a new file via <code>write_file</code> emits virtually the same tokens as <code>cat &gt; file &lt;&lt;'EOF'</code>—there are no output tokens left to save.</p>

  <p>What actually dominates end-to-end latency is <b>model round-trips</b>. Looking closely at reads, writes, and edits across those 40 tasks shows how much work <code>bash</code> quietly batches into single turns:</p>

  <figure class="fig">
    <p class="fig-title">Share of file operations batched inside one bash turn (40 real tasks)</p>
    <div class="bars">
      <div class="bar-row">
        <div class="bar-head">
          <strong>Read-only operations (181)</strong>
          <span>91.2% multi-step batched (165) · 8.8% single-file read (16)</span>
        </div>
        <div class="bar-track"><div class="bar-fill" style="width:91.2%"></div></div>
      </div>
      <div class="bar-row">
        <div class="bar-head">
          <strong>File creation / writes (227)</strong>
          <span>85.0% multi-file or chained verify (193) · 15.0% isolated write (34)</span>
        </div>
        <div class="bar-track"><div class="bar-fill" style="width:85%"></div></div>
      </div>
      <div class="bar-row">
        <div class="bar-head">
          <strong>In-place edits (83)</strong>
          <span>92.8% chained with check / render (77) · 7.2% edit only (6)</span>
        </div>
        <div class="bar-track"><div class="bar-fill" style="width:92.8%"></div></div>
      </div>
    </div>
    <div class="bar-legend">
      <span class="leg-item"><i class="leg-sw" style="background:var(--bar-a)"></i>Batched in one bash call (1 LLM turn)</span>
      <span class="leg-item"><i class="leg-sw" style="background:var(--bar-b)"></i>Isolated single-file call</span>
    </div>
    <figcaption class="fig-cap">In 38 of the 77 chained edits, the worker also used <code>bash</code>'s inline <code>view</code> field to inspect rendered screenshots in the exact same tool return—collapsing patch, render, and visual check into a single model turn.</figcaption>
  </figure>

  <p>Splitting out <code>edit_file</code> breaks that single-turn chain. After editing CSS or JS with <code>edit_file</code>, the model cannot run <code>node --check</code> and a headless screenshot in the same call because the check depends on the write completing first. It has to wait for the edit to return, then spend a second full reasoning turn invoking <code>bash</code>. On a heavy reasoning model, one extra round-trip costs 15 to 30 seconds, whereas running a local Python or <code>sed</code> patch takes tens of milliseconds.</p>

  <figure class="fig">
    <p class="fig-title">One polish cycle on an interactive webpage</p>
    <svg class="flow-svg" viewBox="0 0 680 164" role="img" aria-label="Comparison between 1-turn batched bash and 2-turn split edit_file">
      <!-- Row 1: Bash -->
      <text x="0" y="18" fill="var(--ink)" font-size="13" font-weight="600">Bash only (1 model turn)</text>
      <rect x="0" y="28" width="552" height="36" rx="4" fill="var(--card)" stroke="var(--ink)" stroke-width="1.2"/>
      <text x="14" y="50" fill="var(--ink)" font-size="11.5" font-family="var(--num)">patch index.html &amp;&amp; node --check &amp;&amp; render shot.png  +  view:["shot.png"]</text>
      <rect x="566" y="32" width="108" height="28" rx="14" fill="var(--spark)"/>
      <text x="620" y="50" text-anchor="middle" fill="var(--spark-ink)" font-size="12" font-weight="600">1 round-trip</text>

      <!-- Divider -->
      <line x1="0" y1="84" x2="680" y2="84" stroke="var(--line)" stroke-dasharray="3 4"/>

      <!-- Row 2: Split edit_file -->
      <text x="0" y="106" fill="var(--mute)" font-size="13" font-weight="600">With separate edit_file (forces 2 sequential turns)</text>
      <rect x="0" y="116" width="194" height="36" rx="4" fill="none" stroke="var(--line-2)" stroke-width="1.2"/>
      <text x="14" y="138" fill="var(--ink-2)" font-size="11.5" font-family="var(--num)">1. edit_file(index.html)</text>
      <path d="M 202 134 L 262 134" stroke="var(--mute)" stroke-width="1.3" fill="none"/>
      <polygon points="262,130 270,134 262,138" fill="var(--mute)"/>
      <text x="204" y="126" fill="var(--mute)" font-size="11" font-weight="600">+1 LLM turn</text>
      <rect x="276" y="116" width="276" height="36" rx="4" fill="none" stroke="var(--line-2)" stroke-width="1.2"/>
      <text x="290" y="138" fill="var(--ink-2)" font-size="11.5" font-family="var(--num)">2. bash(check &amp;&amp; render) + view</text>
      <text x="620" y="138" text-anchor="middle" fill="var(--mute)" font-size="12" font-weight="600">2 round-trips</text>
    </svg>
    <figcaption class="fig-cap">In iterative visual tasks, avoiding an extra reasoning turn dwarfs any micro-optimization in how the edit itself is formatted.</figcaption>
  </figure>

  <p>The same holds for <code>read_file</code> and <code>write_file</code>. Over 91% of read-only calls bundle <code>ls</code>, <code>rg</code>, and line-sliced reads into one command—fetching everything in one turn while keeping context lean. Multimodal reads (images, PDFs, web pages) already have <code>view_image</code> and dedicated CLI readers. And 85% of writes either emit multiple files together or immediately execute a check, which a single-file <code>write_file</code> tool would only fragment.</p>

  <h2>Why coding IDEs split them out—and why a personal agent doesn't</h2>
  <p>Coding agents like Claude Code and Cursor don't split out <code>read</code>, <code>write</code>, and <code>edit</code> because those tools are faster than <code>bash</code>. They do it for IDE UX and permission granularity.</p>

  <div class="tbl-wrap">
    <table class="cmp">
      <thead>
        <tr>
          <th>Dimension</th>
          <th>Coding IDE Agent</th>
          <th>Personal Agent (Miu)</th>
        </tr>
      </thead>
      <tbody>
        <tr>
          <td>Primary reason</td>
          <td>IDE chrome: inline file diffs, separate read/write approval prompts, LSP diagnostics</td>
          <td>Headless background execution; the user cares about the finished deliverable, not file diffs</td>
        </tr>
        <tr>
          <td>Typical workload</td>
          <td>Refactoring large existing repos across dozens of files</td>
          <td>Research, phone and browser errands, notes, and self-contained deliverables</td>
        </tr>
        <tr>
          <td>Security boundary</td>
          <td>Tool-level allowlists (auto-approve reads, prompt on writes/shell)</td>
          <td>OS-level sandbox (<code>sandbox-exec</code> / dual-UID) and protected paths in one place</td>
        </tr>
        <tr>
          <td>Model portability</td>
          <td>Often tuned to one family's format (e.g. <code>apply_patch</code> diff grammar)</td>
          <td>Must swap frontier models freely; every model speaks <code>bash</code> natively</td>
        </tr>
      </tbody>
    </table>
  </div>

  <p>Security surface and model portability matter here too. In Miu, every <code>bash</code> command runs inside an OS sandbox with a single set of protected-path rules. Adding application-layer file tools means duplicating symlink resolution and write guards in Node, doubling the surface for bypass bugs. Likewise, patch formats like <code>apply_patch</code> are tightly coupled to specific model training distributions and often trigger syntax errors on other model families, while extra tool schemas add permanent prefix tokens to every chat, search, or phone task that never touches a file.</p>

  <h2>When we would revisit this</h2>
  <p>Keeping the tool list minimal is a pragmatic call, not dogma. Right now, the real latency bottleneck on webpage tasks is extra rounds of reading guides, checking, publishing, and re-verifying—trimming those saves far more time than adding an edit tool.</p>

  <p>If future production traces shift toward heavy multi-file refactoring on large existing repositories—and real data shows full-file rewrites burning output tokens or shell edits failing repeatedly—we will run a controlled before/after benchmark on real cases and reconsider. Until then, giving the model a single well-sandboxed <code>bash</code> tool stays both simpler and faster.</p>
</div>
{:/nomarkdown}
{% endraw %}
