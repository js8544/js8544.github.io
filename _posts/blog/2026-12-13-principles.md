---
layout: post
title: "Design Principles for Agents"
title_translated: "做 Agent 的工程与设计原则"
categories: blog
excerpt: "Principles for the harness, context, tools, tests, and evals, distilled from running agents in production."
tags: [AI, agents, engineering]
date: 2026-12-13
---
{% raw %}
{::nomarkdown}
<style>
.ml-prin {
  --bg: #FAF8F4;
  --ink: #142247;
  --ink-2: #55607D;
  --mute: #55607D;
  --line: rgba(20, 34, 71, 0.12);
  --line-2: rgba(20, 34, 71, 0.24);
  --soft: rgba(232, 220, 200, 0.38);
  --ok: #142247;
  --no: #8A92A3;
  --font: "Outfit", "Noto Sans SC", "PingFang SC", "Hiragino Sans GB", "Microsoft YaHei", system-ui, sans-serif;
  --num: "JetBrains Mono", ui-monospace, Menlo, Consolas, monospace;
}
@media (prefers-color-scheme: dark) {
  :root:not([data-theme="light"]) .ml-prin {
    --bg: #142247;
    --ink: #FFFFFF;
    --ink-2: #E8DCC8;
    --mute: rgba(232, 220, 200, 0.78);
    --line: rgba(232, 220, 200, 0.16);
    --line-2: rgba(232, 220, 200, 0.32);
    --soft: rgba(232, 220, 200, 0.12);
    --ok: #EAFE67;
    --no: rgba(232, 220, 200, 0.54);
    color-scheme: dark;
  }
}
:root[data-theme="dark"] .ml-prin,
:root[data-shown-theme="dark"] .ml-prin {
  --bg: #142247;
  --ink: #FFFFFF;
  --ink-2: #E8DCC8;
  --mute: rgba(232, 220, 200, 0.78);
  --line: rgba(232, 220, 200, 0.16);
  --line-2: rgba(232, 220, 200, 0.32);
  --soft: rgba(232, 220, 200, 0.12);
  --ok: #EAFE67;
  --no: rgba(232, 220, 200, 0.54);
}
.ml-prin a { color: inherit; text-decoration: none; border-bottom: 1px solid var(--mute); overflow-wrap: anywhere; }
.ml-prin a:hover { border-color: var(--ink); }
.ml-prin { flex-direction: column; gap: 22px; }
.ml-prin .title { font-size: 28px; line-height: 1.3; font-weight: 600; margin: 0; letter-spacing: -.01em; text-wrap: balance; }
.ml-prin .date { color: var(--mute); font-size: 14px; margin: -14px 0 8px; }
.ml-prin h2 { font-size: 20px; line-height: 1.4; font-weight: 600; margin: 40px 0 0; padding-top: 24px; border-top: 1px solid var(--ink); text-wrap: balance; }
.ml-prin p { margin: 0; }
.ml-prin p b { font-weight: 600; }
.ml-prin .stand { font-size: 16px; }
.ml-prin .lead { color: var(--ink-2); font-size: 15.5px; }
.ml-prin .tldr { border-left: 2px solid var(--ink); padding: 2px 0 2px 18px; display: flex; flex-direction: column; gap: 8px; font-size: 15px; }
.ml-prin .toc { display: flex; flex-wrap: wrap; gap: 8px 18px; font-size: 14px; color: var(--mute); padding: 12px 0; border-top: 1px solid var(--line); border-bottom: 1px solid var(--line); }
.ml-prin .toc a { color: var(--ink-2); border-bottom-color: var(--line-2); }
.ml-prin .items { display: flex; flex-direction: column; gap: 24px; margin-top: 4px; }
.ml-prin .item { display: flex; flex-direction: column; gap: 8px; padding-top: 18px; border-top: 1px solid var(--line); }
.ml-prin .item:first-child { border-top: 0; padding-top: 4px; }
.ml-prin .item-head { font-size: 16px; line-height: 1.75; }
.ml-prin .num { font-family: var(--num); font-size: 13px; color: var(--mute); margin-right: 8px; font-variant-numeric: tabular-nums; }
.ml-prin .item-head b { font-weight: 600; }
.ml-prin .ex { display: flex; flex-direction: column; gap: 5px; margin-left: 2px; padding-left: 14px; border-left: 2px solid var(--line-2); font-size: 14.5px; line-height: 1.75; color: var(--ink-2); }
.ml-prin .ex .no::before { content: "✗ "; color: var(--no); font-weight: 600; }
.ml-prin .ex .ok::before { content: "✓ "; color: var(--ok); font-weight: 600; }
.ml-prin code { font-family: var(--num); font-size: .88em; background: var(--soft); padding: 1px 5px; border-radius: 3px; }
@media (max-width: 640px) {
.ml-prin .title { font-size: 24px; }
}

.ml-prin { display: flex; flex-direction: column; gap: 22px; }
.ml-prin h2 { margin: 40px 0 0; padding-top: 24px; border-top: 1px solid var(--ink); font-size: 20px; }
.ml-prin p { margin: 0; }
.ml-prin .ml-origin { font-size: 13.5px; color: var(--mute); margin: -6px 0 4px; }

</style>
<div class="ml-prin">
<p class="ml-origin">Originally published on <a href="https://miulab.ai/blog/principles/">Miu Lab</a>.</p>
<p class="stand">Over the past few months we have been running a personal agent continuously in everyday life—adding capabilities, reading production traces every day, fixing failures, and writing evals. What usually slows down or breaks an agent system is not a weak model, but well-meaning engineering piled on top of it: hardcoded rules that second-guess the model, ever-thicker prompt patches, product specifics welded into the core runtime, and brittle tests tied to wording instead of behavior.</p>

  <p>These are the principles we collected from real production bugs and design mistakes. They govern our general runtime harness, the products built on top of it, our tools, tests, and benchmarks. Each principle comes with a concrete contrast: what not to do (✗) and what to do instead (✓).</p>

  <div class="tldr">
    <p><b>Two overarching rules behind everything else:</b></p>
    <p>1. <b>Simplicity first.</b> Build the smallest version whose experience is good enough. If a feature only stands up with heavy extra machinery, leave it out.</p>
    <p>2. <b>Everything is files and commands.</b> Do not invent framework abstractions. Give the agent atomic CLI and file primitives, and let it handle the rest.</p>
  </div>

  <nav class="toc" aria-label="Contents">
    <a href="#en-s1">1. Harness &amp; Product</a>
    <a href="#en-s2">2. Context, not Control</a>
    <a href="#en-s3">3. Prompts &amp; Context</a>
    <a href="#en-s4">4. Tools</a>
    <a href="#en-s5">5. Testing</a>
    <a href="#en-s6">6. Benchmarks</a>
  </nav>

  <h2 id="en-s1">1. Harness and Product</h2>
  <p class="lead">It is easy to let the runtime kernel, product logic, and one user's personal habits melt into one codebase. Once that happens, every UI tweak touches the core, and reusing the runtime for another product or benchmark becomes painful. The boundary is simple: ask where a rule still holds true.</p>
  <div class="items">
    <div class="item">
      <p class="item-head"><span class="num">1.1</span><b>The harness is a general kernel.</b> Products and evals are two sets of plugins on the same harness; the kernel is not customized for either.</p>
      <div class="ex">
        <p class="no">An eval wants a log that classifies every message by type, so a message classifier gets added to the kernel.</p>
        <p class="ok">The kernel records each message's source and timestamp faithfully (useful to products too), and the eval does its own classification.</p>
      </div>
    </div>
    <div class="item">
      <p class="item-head"><span class="num">1.2</span><b>Put things where they hold true.</b> What holds across environments belongs in the harness; what holds only in one environment belongs in a plugin or the user's own data. A user's preferences—tone, schedule, habits—never go in the harness.</p>
      <div class="ex">
        <p class="no">Writing "use more stickers and talk like a real person on chat apps" into the harness prompt.</p>
        <p class="ok">That is one user's preferred style; it lives in that user's own profile file, and another user can write a different one.</p>
      </div>
    </div>
    <div class="item">
      <p class="item-head"><span class="num">1.3</span><b>Do not turn policy into config.</b> "When to do what" is policy—let users express it with general atomic primitives instead of adding dedicated config keys to the harness.</p>
      <div class="ex">
        <p class="no">Adding <code>every: 60</code> and <code>night: "0-8"</code> to config so the daemon schedules hourly background runs—then having to add more config and code as soon as weekend rules come up.</p>
        <p class="ok">Providing one generic cron-based wakeup command. Users schedule whatever cadence they want; changing the schedule never touches the harness.</p>
      </div>
    </div>
    <div class="item">
      <p class="item-head"><span class="num">1.4</span><b>Models and channels are each an abstraction layer.</b> Do not overfit to one model or one messaging app.</p>
      <div class="ex">
        <p class="no">Noticing that one model over-verifies and adding "do not verify twice" to the global prompt.</p>
        <p class="ok">Keep prompts about identity and judgment so another model works unchanged. Let each channel declare its capabilities (quotes, stickers, mentions) and surface only what the active channel supports.</p>
      </div>
    </div>
  </div>

  <h2 id="en-s2">2. Context, not Control</h2>
  <p class="lead">This section governs the harness (product plugins may still offer their own conveniences). Teams often wrap agents in deterministic guards—keyword triggers, content filters, automatic retries, and silent fallbacks. As frontier models improve, these hardcoded controls stop helping and start hurting: they cannot handle messy real-world cases, yet they starve the model of facts it needed to make a sane call.</p>
  <div class="items">
    <div class="item">
      <p class="item-head"><span class="num">2.1</span><b>Assume the model is smart enough.</b> The harness provides facts and atomic capabilities, not judgment.</p>
      <div class="ex">
        <p class="no">After an agent takes a detour in one test, adding three rules to the tool docs: "stop once you see a result", "do not use command X".</p>
        <p class="ok">Tool docs state only what the tool can do and what it will refuse.</p>
      </div>
    </div>
    <div class="item">
      <p class="item-head"><span class="num">2.2</span><b>Judgment belongs to the agent.</b> Whether to speak, what to say, which channel to use, whether to retry or escalate, and what counts as private are all the agent's call.</p>
      <div class="ex">
        <p class="no">Hardcoding: if a message gets no reply for 10 minutes, automatically place a phone call.</p>
        <p class="ok">Tell the agent which channels the person has and what each can do right now; let the agent decide whether and how to follow up.</p>
      </div>
    </div>
    <div class="item">
      <p class="item-head"><span class="num">2.3</span><b>No a priori code judgments.</b> Do not trigger on keywords or plain text, and do not build in content classifiers. Protocol-level facts (like a chat app's native mention list) can be passed through as-is.</p>
      <div class="ex">
        <p class="no">Waking the agent whenever its name appears in plain group text; using regexes to detect ID numbers and hide them automatically.</p>
        <p class="ok">Passing through a native protocol @-mention as a fact. Letting the agent decide what is sensitive and store it in the private vault.</p>
      </div>
    </div>
    <div class="item">
      <p class="item-head"><span class="num">2.4</span><b>Let the agent see more.</b> The harness does not hide, trim, or truncate on the agent's behalf. When constraints matter, give it the mechanism, consequences, and real numbers.</p>
      <div class="ex">
        <p class="no">Hard-capping handovers at 2,000 characters and slicing off the rest; showing only the "public slice" of memory in group chats.</p>
        <p class="ok">Tell it the real numbers: the budget is 30k tokens, the previous handover takes 7k, and this is how much raw history remains. In a group chat, everyone in the group sees what you send. Let it decide.</p>
      </div>
    </div>
    <div class="item">
      <p class="item-head"><span class="num">2.5</span><b>Facts given to the agent must be true.</b> One untrue statement makes the model invent workarounds.</p>
      <div class="ex">
        <p class="no">Telling the handover prompt "after this you will only see this handover" when system prompts and memory are actually re-injected every turn—causing the model to copy stale rules forward forever.</p>
        <p class="ok">State accurately what is carried on every turn and what is not.</p>
      </div>
    </div>
    <div class="item">
      <p class="item-head"><span class="num">2.6</span><b>When something cannot be done, say so plainly.</b> Commands and channels report errors honestly; they do not silently downgrade, reroute, retry, or cover for the agent.</p>
      <div class="ex">
        <p class="no">Silently routing a mistyped recipient to another channel; sending the model's final text automatically when it forgot to call the send command.</p>
        <p class="ok">Refuse the action and state clearly why it failed and what the right syntax is.</p>
      </div>
    </div>
    <div class="item">
      <p class="item-head"><span class="num">2.7</span><b>No automatic "thoughtful" extras.</b> Whether to attach an image or @-mention someone is the agent's decision; the harness hands back the artifacts and stops.</p>
      <div class="ex">
        <p class="no">Automatically attaching a full-page screenshot whenever a channel supports images; automatically @-mentioning whoever asked a question in a group.</p>
        <p class="ok">Return the share link and the screenshot path, and let the agent choose whether to send the image or mention anyone.</p>
      </div>
    </div>
    <div class="item">
      <p class="item-head"><span class="num">2.8</span><b>There is only one agent.</b> Whoever speaks to it, it is the same agent with the same memory and tools. The harness only tells it who is speaking and who can see the reply.</p>
      <div class="ex">
        <p class="no">Swapping in a stripped-down "receptionist mode" prompt with no tools or memory whenever a stranger sends a message.</p>
        <p class="ok">State in the current context: this speaker is unrecognized, and only they can see your reply.</p>
      </div>
    </div>
    <div class="item">
      <p class="item-head"><span class="num">2.9</span><b>Treat the model like a person and trust its alignment.</b> People walk into different rooms carrying their full memory and decide what is appropriate to share; models can too. Give the agent natural context instead of preemptively lobotomizing it for hypothetical leaks that have not happened.</p>
      <div class="ex">
        <p class="no">Stripping recent activity, memory, or private context out of group chats beforehand out of fear it might blurt something out.</p>
        <p class="ok">Carry memory and recent activity as usual, state clearly which room it is in and who can read it, and trust the model to judge what to say.</p>
      </div>
    </div>
  </div>

  <h2 id="en-s3">3. Prompts and Context</h2>
  <p class="lead">In a long-running agent, context is far more than a static system prompt. It includes per-turn state, conversation history, tool outputs, memories and handovers written by the model itself, and instructions passed from a front-end router to background workers. How this context is structured determines both behavior quality and prefix-cache efficiency.</p>
  <div class="items">
    <div class="item">
      <p class="item-head"><span class="num">3.1</span><b>State capabilities, boundaries, and consequences only.</b> No lecturing, no workflow coaching, and no "don't do X" patches aimed at model quirks.</p>
      <div class="ex">
        <p class="no">"Try to finish within 8 steps." "Don't report extra things unless asked." "Do more on your own and tell the user right away when you find something good."</p>
        <p class="ok">"Here are the commands you have." "Get user approval before spending money or posting publicly." "Public posts are visible to friends and the user without surrounding context."</p>
      </div>
    </div>
    <div class="item">
      <p class="item-head"><span class="num">3.2</span><b>Fix the tool first.</b> When the model underperforms, fix bugs, add missing capabilities, and clarify error messages before adding prompt patches.</p>
      <div class="ex">
        <p class="no">The agent keeps publishing text-only posts, so you add "always attach an image" to the prompt.</p>
        <p class="ok">You check the code and find the post command could not upload images in the first place. Add image support to the command.</p>
      </div>
    </div>
    <div class="item">
      <p class="item-head"><span class="num">3.3</span><b>Say each thing in one place only.</b></p>
      <div class="ex">
        <p class="no">Group-chat etiquette is written once in the system prompt, once in memory, and once in code constants—and the three versions drift apart.</p>
        <p class="ok">Put all voice and tone guidance in one dedicated file and nowhere else.</p>
      </div>
    </div>
    <div class="item">
      <p class="item-head"><span class="num">3.4</span><b>Write principles, not special cases.</b></p>
      <div class="ex">
        <p class="no">"Group A is playful so chime in more." "When someone in Group B teases you, reply once or twice and stop."</p>
        <p class="ok">"Most group messages are not addressed to you. Reply only when spoken to, and keep it as brief as everyone else in the group."</p>
      </div>
    </div>
    <div class="item">
      <p class="item-head"><span class="num">3.5</span><b>Use real examples instead of adjectives.</b> Put good and bad examples side by side; if you want a specific style, name it plainly.</p>
      <div class="ex">
        <p class="no">"Sound natural and avoid sounding like an AI."</p>
        <p class="ok">"Asked 'where should we go this weekend?': 'Let's go hiking, nice weather' (good); 'Here are a few weekend outing suggestions:' (bad)."</p>
      </div>
    </div>
    <div class="item">
      <p class="item-head"><span class="num">3.6</span><b>To get more of a behavior, make it easier.</b> Lower the friction instead of persuading.</p>
      <div class="ex">
        <p class="no">"Use stickers more often."</p>
        <p class="ok">Show available stickers and their IDs directly, and state that dropping a sticker does not count as interrupting.</p>
      </div>
    </div>
    <div class="item">
      <p class="item-head"><span class="num">3.7</span><b>Keep principles intact; trim examples if needed.</b></p>
      <div class="ex">
        <p class="no">Truncating a file from the bottom when it gets long, slicing half the principles off.</p>
        <p class="ok">Drop the oldest examples first and leave every principle untouched.</p>
      </div>
    </div>
    <div class="item">
      <p class="item-head"><span class="num">3.8</span><b>Stable things first, changing things last, append-only history.</b> This is what keeps prefix cache hits high. Layer by change frequency: cross-conversation constants in the system prompt, thread-level constants in the first message, per-turn deltas appended at the end. Never rewrite earlier messages, tool schemas, or their order.</p>
      <div class="ex">
        <p class="no">Putting frequently changing memory at the top of the system prompt; replacing earlier image blocks with text placeholders when persisting a thread, invalidating the cache downstream.</p>
        <p class="ok">Keep the system prompt immutable, append changing state and new notes to the current turn, resize large images before entry, and leave them untouched in the prefix until the whole thread rolls over.</p>
      </div>
    </div>
    <div class="item">
      <p class="item-head"><span class="num">3.9</span><b>Keep context consistent across call types.</b> Conversations, foreground workers, background tasks, and memory consolidation should share the same baseline context.</p>
      <div class="ex">
        <p class="no">Background tasks lack the agent's voice guide; memory consolidation inherits a worker prompt saying "hand your result back to the router" even though nobody reads it there.</p>
        <p class="ok">Carry the same persona and voice everywhere, and describe each call type's actual role accurately.</p>
      </div>
    </div>
    <div class="item">
      <p class="item-head"><span class="num">3.10</span><b>What the model writes is context too.</b> Handovers and memories are subject to the same standards.</p>
      <div class="ex">
        <p class="no">The model writes "do not touch any pending tasks" into a handover, and that sentence propagates forward and stalls tasks all night.</p>
        <p class="ok">When auditing prompts in code, audit model-written handovers and memory files too.</p>
      </div>
    </div>
    <div class="item">
      <p class="item-head"><span class="num">3.11</span><b>Agent-to-agent messages are prompts too.</b> Task specs, steers, and handovers follow the same rules—and the prompt guiding how to write them should explain mechanics and consequences, not prescribe a checklist.</p>
      <div class="ex">
        <p class="no">Telling the router "always specify exact completion criteria and deliverables in the task spec"—so when the user didn't, the router invents constraints and the worker obeys them literally.</p>
        <p class="ok">Attach the user's verbatim words automatically, and tell the router: the worker cannot tell which sentence came from the user and which you added, so it will follow every sentence.</p>
      </div>
    </div>
    <div class="item">
      <p class="item-head"><span class="num">3.12</span><b>User-requested behaviors live in user data.</b> Explicit user preferences can be saved verbatim, but in the user's own files, never in the harness.</p>
      <div class="ex">
        <p class="no">A user says "send a sticker when things get awkward", and that rule gets hardcoded into the harness router.</p>
        <p class="ok">Write it into that user's own profile file.</p>
      </div>
    </div>
    <div class="item">
      <p class="item-head"><span class="num">3.13</span><b>Three layers of information: resident prompt, on-demand loading, and filesystem lookup.</b> Place data by frequency and size—do not stuff large optional payloads into the prefix (cached reads still cost money and latency), and do not hide data from the agent either.</p>
      <div class="ex">
        <p class="no">Dumping 60 KB of chat logs into every background task at startup; cramming full usage docs for a dozen channel subcommands into every system prompt.</p>
        <p class="ok">Layer 1 (resident prompt): core rules and short indexes (memory overview, frequently used skills). Layer 2 (on-demand): load full skills, threads, or task details with one command when needed. Layer 3 (filesystem): keep raw logs and long-tail files on disk for the agent to inspect with <code>rg</code> and <code>cat</code>.</p>
      </div>
    </div>
    <div class="item">
      <p class="item-head"><span class="num">3.14</span><b>Compact in chunks; avoid frequent resets.</b> Every compaction, thread reset, or mid-run restart forces a cold cache miss. Keep cache keys stable and compact a large block once at the threshold rather than resetting constantly.</p>
      <div class="ex">
        <p class="no">Restarting a thread as soon as context grows slightly, or rewriting and reordering prior messages every few steps.</p>
        <p class="ok">Append within budget to ride the cache; when approaching the limit, write one handover that folds a big chunk at once, then keep appending.</p>
      </div>
    </div>
    <div class="item">
      <p class="item-head"><span class="num">3.15</span><b>Manage context limits with model-reported token counts, not static estimates.</b> Character-based heuristics can be off by an order of magnitude on images or dense tool outputs.</p>
      <div class="ex">
        <p class="no">Estimating every image as 1,500 tokens when high-resolution screenshots actually cost 15,000, leaving a thread running at 80k+ tokens for a dozen turns while thinking it is under 40k.</p>
        <p class="ok">Trigger rollovers and compactions from the model's reported input token usage, using estimates only as a fallback.</p>
      </div>
    </div>
  </div>

  <h2 id="en-s4">4. Tools</h2>
  <p class="lead">Tooling for agents tends to drift to one of two extremes: wrap nothing and make the agent click through a browser for a hundred steps, or build custom wrappers around every website and CLI until maintenance collapses and real errors disappear. Let usage logs draw the line.</p>
  <div class="items">
    <div class="item">
      <p class="item-head"><span class="num">4.1</span><b>Dedicated commands for frequent actions; general tools (browser, phone) for the long tail.</b> Decide what is frequent from runtime logs, not guesses.</p>
      <div class="ex">
        <p class="no">Opening a browser for every web lookup (100+ steps per research task)—or writing a bespoke CLI for every single website.</p>
        <p class="ok">Logs show research is frequent, so provide dedicated search and page-read commands (dropping research to ~20 steps). Keep logged-in websites on the browser.</p>
      </div>
    </div>
    <div class="item">
      <p class="item-head"><span class="num">4.2</span><b>Document external tool limits in the manual; do not wrap them away.</b> State measured facts rather than adding hidden queues and retry layers.</p>
      <div class="ex">
        <p class="no">A third-party CLI hits HTTP 429 under concurrency, so you write a wrapper script that silently queues and retries on the agent's behalf.</p>
        <p class="ok">Write in its manual: how many concurrent calls fail, what the exact error looks like, and to wait a few seconds before retrying.</p>
      </div>
    </div>
    <div class="item">
      <p class="item-head"><span class="num">4.3</span><b>Group external services into category skills, loaded on demand.</b> Do not dump tool inventories into prompts or config.</p>
      <div class="ex">
        <p class="no">Listing every CLI installed on the machine inside the worker prompt.</p>
        <p class="ok">One skill per category (travel, shopping, maps). Keep the most-used ones visible; let the agent search the rest on demand.</p>
      </div>
    </div>
    <div class="item">
      <p class="item-head"><span class="num">4.4</span><b>Commands return text and facts only.</b> How to use them is up to the agent.</p>
      <div class="ex">
        <p class="no">A page-reading command automatically injects every image on the page into the model's context.</p>
        <p class="ok">Return text and local image paths; let the agent call its image-viewing tool if it wants to look.</p>
      </div>
    </div>
  </div>

  <h2 id="en-s5">5. Testing</h2>
  <p class="lead">Agent code and prompts evolve fast. Tests pinned to exact prompt wording, internal helpers, or fixed sleeps stop protecting you and only create drag; conversely, passing mock-model unit tests alone cannot tell you whether a real model got better or regressed in production.</p>
  <div class="items">
    <div class="item">
      <p class="item-head"><span class="num">5.1</span><b>Test behavior, not implementation details or prompt wording.</b></p>
      <div class="ex">
        <p class="no">Asserting that paragraph 3 of the system prompt equals an exact string, or that an internal helper was called twice.</p>
        <p class="ok">Send a message in, and assert that the reply was delivered, the task was recorded, and the right file was written.</p>
      </div>
    </div>
    <div class="item">
      <p class="item-head"><span class="num">5.2</span><b>Run tests against temporary data directories.</b> Never touch live data.</p>
      <div class="ex">
        <p class="no">Iterating on prompts inside the live data directory so test chats get filed into real user memory.</p>
        <p class="ok">Give every test its own isolated temp directory and clean it up on exit.</p>
      </div>
    </div>
    <div class="item">
      <p class="item-head"><span class="num">5.3</span><b>Avoid duplicate tests; fix timing bugs instead of lengthening sleeps.</b></p>
      <div class="ex">
        <p class="no">A flaky test fails occasionally, so <code>sleep(1000)</code> becomes <code>sleep(5000)</code>; the same behavior is tested across three separate files.</p>
        <p class="ok">Use a simulated clock or wait on an explicit condition; test each behavior once.</p>
      </div>
    </div>
    <div class="item">
      <p class="item-head"><span class="num">5.4</span><b>Before deploying behavior changes, run real-case A/B validation in an isolated mock environment.</b> Green unit tests only prove the code does not crash—not that the agent actually improved or avoided regressions.</p>
      <div class="ex">
        <p class="no">Editing prompts, context assembly, or core routing, running mock-model unit tests, and shipping straight to production until users hit regressions.</p>
        <p class="ok">Sample real production bad cases and good cases (conversation slices and task logs), run old vs. new side-by-side in isolation, and ship only once bad cases improve without regressing good ones.</p>
      </div>
    </div>
  </div>

  <h2 id="en-s6">6. Benchmarks</h2>
  <p class="lead">These lessons come from building <a href="/blog/miulifebench/">MiuLifeBench</a> and our internal evaluation suites. Without honest, repeatable benchmarks grounded in real life, prompt iteration and model swaps quickly turn into guesswork.</p>
  <div class="items">
    <div class="item">
      <p class="item-head"><span class="num">6.1</span><b>Pull tasks from real failures, and start early.</b></p>
      <div class="ex">
        <p class="no">Waiting until the taxonomy is perfect, or inventing clean synthetic scenarios from scratch.</p>
        <p class="ok">Turn real user complaints directly into benchmark traps (asked to pay with a gift card, charged the default bank card). Every new production failure becomes a new task.</p>
      </div>
    </div>
    <div class="item">
      <p class="item-head"><span class="num">6.2</span><b>One benchmark, one purpose—and state what it cannot measure.</b></p>
      <div class="ex">
        <p class="no">Building one composite score that tries to measure everything, leaving you guessing what to fix when it drops.</p>
        <p class="ok">A conversational-judgment eval measures when to speak and which channel to use—and states explicitly that it cannot judge whether phrasing sounds human.</p>
      </div>
    </div>
    <div class="item">
      <p class="item-head"><span class="num">6.3</span><b>Tasks must be fair: unambiguous, backed by a passing reference solution, and balanced on both sides.</b></p>
      <div class="ex">
        <p class="no">The prompt never specifies an output path while the grader expects one; every task rewards speaking, so tuning makes the agent overly chatty.</p>
        <p class="ok">A task enters the suite only after a reference solution passes; tasks that require speaking and tasks that require staying quiet are roughly balanced.</p>
      </div>
    </div>
    <div class="item">
      <p class="item-head"><span class="num">6.4</span><b>Put the difficulty in the environment, not in the prompt.</b></p>
      <div class="ex">
        <p class="no">Writing "remember to use the gift card" in the prompt while checkout always succeeds, making every model score the same.</p>
        <p class="ok">The prompt simply says "pay off the credit card." Without specifying a method, the default card gets charged—and the critical detail is buried in two thousand chat messages.</p>
      </div>
    </div>
    <div class="item">
      <p class="item-head"><span class="num">6.5</span><b>Grade outcomes, not trajectories; start every run from a clean state.</b></p>
      <div class="ex">
        <p class="no">Trusting that the agent said "booked", penalizing it for skipping a specific query tool, or letting leftover files from a prior run inflate scores.</p>
        <p class="ok">Verify whether the order exists and which card was charged; reset the world cleanly before every run.</p>
      </div>
    </div>
    <div class="item">
      <p class="item-head"><span class="num">6.6</span><b>Use code graders wherever possible. Humans define subjective rubrics, and model judges must be calibrated against humans first.</b></p>
      <div class="ex">
        <p class="no">Asking one LLM judge to rate accuracy, politeness, and naturalness from 1 to 10 all at once.</p>
        <p class="ok">Check actions with code; for subjective quality, have humans label a calibration set first and use a model judge only after it agrees with human labels.</p>
      </div>
    </div>
    <div class="item">
      <p class="item-head"><span class="num">6.7</span><b>Read the traces: suspect the task before the model, and make sure conclusions clear the noise floor.</b></p>
      <div class="ex">
        <p class="no">Declaring A better than B at 74% vs. 69% when the confidence interval is ±12 points.</p>
        <p class="ok">Inspect transcripts to catch grader bugs; run multiple trials, report intervals, and draw conclusions only when gaps exceed noise.</p>
      </div>
    </div>
    <div class="item">
      <p class="item-head"><span class="num">6.8</span><b>Tune on dev, touch test once, and never leak the rubric into the model.</b></p>
      <div class="ex">
        <p class="no">Copying test cases into the prompt as few-shot examples and celebrating a higher score.</p>
        <p class="ok">Iterate prompts on the dev set only, and run the held-out test set once when locking a release.</p>
      </div>
    </div>
  </div>
</div>
{:/nomarkdown}
{% endraw %}
