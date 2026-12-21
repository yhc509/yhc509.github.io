---
title: "AI E2E Test Automation System"
date: 2026-10
description: "An architecture for giving AI agents hands (input) and eyes (state and screenshots) inside a game, combining exploratory runs, deterministic scripts, and self-diagnosis loops."
marp: true
theme: presentation
size: "16:9"
paginate: true
html: true
lang: en
draft: true
style: |
  section { padding: 48px 60px 42px; }
  section h1 { margin-block: 0.15em 0.45em; }
  section .cases { display: flex; gap: 16px; margin: 14px 0 18px; }
  section .case { flex: 1; background: #f4f7fb; border: 1px solid #dbe4f0; border-radius: 12px; padding: 14px 16px; font-size: 0.72em; line-height: 1.48; }
  section .case h3 { margin: 0 0 8px; font-size: 1.06em; color: #1e3a5f; }
  section .case ul { margin: 0 0 8px; padding-left: 1.2em; }
  section .case .src { margin: 0; font-size: 0.86em; }
  section .box { background: #f4f7fb; border: 1.5px solid #2a7ae2; border-radius: 12px; padding: 14px 18px; margin-top: 14px; font-size: 0.82em; }
  section .box.ok { background: #e9f6ee; border-color: #2e9e5b; color: #175c33; font-weight: 400; }
  section .box.warn { background: #fdf3e0; border-color: #d97706; color: #7a4c00; font-weight: 400; }
  section .box strong { display: block; margin-bottom: 4px; color: #1e3a5f; }
  section .box.ok strong { color: #175c33; }
  section .box.warn strong { color: #8a5a00; }
  section .log { background: #f8fafc; border: 1.5px solid #1e3a5f; border-radius: 12px; padding: 14px 18px; margin: 12px 0 16px; font-size: 0.71em; line-height: 1.52; }
  section .log .hd { font-weight: 700; color: #1e3a5f; margin-bottom: 8px; font-size: 1.05em; }
  section .log table { width: 100%; border-collapse: collapse; margin: 0; font-size: 0.94em; }
  section .log td { border: 0; padding: 4px 8px; vertical-align: top; }
  section .log tr { background: transparent; }
  section .log .ts { font-family: ui-monospace, monospace; color: #55677d; white-space: nowrap; }
  section .log .tag { display: inline-block; min-width: 62px; text-align: center; padding: 1px 8px; border-radius: 999px; font-size: 0.84em; font-weight: 700; color: #fff; background: #2a7ae2; }
  section .log .tag.ui { background: #55677d; }
  section .log .tag.act { background: #2e9e5b; }
  section .log .tag.step { background: #1e3a5f; }
  section .log .tag.err { background: #b03a2e; }
  section .log .res { text-align: right; white-space: nowrap; font-weight: 700; color: #2e9e5b; }
  section .log .res.muted { color: #55677d; font-weight: 500; }
  section .log .res.fail { color: #b03a2e; }
  section.compact table { font-size: 0.7em; }
---

<!-- _class: title -->
<!-- _paginate: false -->

# AI E2E Test Automation System

Giving AI agents hands and eyes inside a game

2026-10

---

# Contents

- 1. Why game E2E automation is hard
- 2. How it works: hands, eyes, and a two-tier model
- 3. Human-like input, transport, and factual timelines
- 4. Diagnosis, reporting, and the procedure feedback loop

---

<!-- _class: divider -->

# 1. Why Game E2E Automation

## Web and API teams already automate this; games hit different walls

---

###### 1. Background

# E2E testing and why games resist automation

End-to-end (E2E) testing checks a full user journey from start to finish, just as a player runs it.

![w:1020](img/en/e2e-flow.svg)

- UI and game logic are tightly coupled, so external test hooks are hard to attach
- The state space is too large to cover every combination up front
- Randomness makes outcomes vary from run to run, complicating reproduction and pass/fail checks

<div class="box ok">
<strong>Seeded randomness makes runs reproducible</strong>
Recording the seed lets the same seed plus the same inputs reproduce the same result.
</div>

As a result, most game testing still relies on people playing through builds by hand.

---

###### 1. Background

# The cost of manual checks

- Some checks are expensive for people to repeat
  - Running the same flow across many option combinations
  - Setting up rare states, resources, or progression steps by hand
  - Repeating the exact same regression checklist on every build
- Even after writing automated tests, maintenance keeps costing time
  - Frequent UI and flow updates break existing scripts
- Coding agents can edit game code, but they cannot verify the result inside the running game

<div class="box">
<strong>What if an AI agent could drive and inspect the game directly?</strong>
Agents could take over repetitive checks and script maintenance while humans focus on judgment calls.
</div>

---

###### 1. Background

# AI E2E automation in web and API teams

Public write-ups already show AI-driven E2E automation working for web and API products.

<div class="cases">
<div class="case">
<h3>Naver · Noir / MAFT (API)</h3>
<ul>
<li>Multi-agent pipeline reads API docs and opens PRs with pytest tests</li>
<li>Generated 60+ tests and found 15+ bugs across 6 Noir APIs</li>
<li>CI integration was held back due to cost and code-style consistency</li>
</ul>
<p class="src"><a href="https://d2.naver.com/helloworld/3088532">d2.naver.com/helloworld/3088532</a></p>
</div>
<div class="case">
<h3>Synapsoft · Kynapse (Web)</h3>
<ul>
<li>Playwright agents (Planner, Generator, Healer) plan, write, and repair tests</li>
<li>Migrating weekly regression checks previously done by 7 people</li>
<li>Parallel runs stalled sessions, so execution shifted to sequential runs</li>
</ul>
<p class="src"><a href="https://www.synapsoft.co.kr/blog/38666/">synapsoft.co.kr/blog/38666</a></p>
</div>
<div class="case">
<h3>LY · Giftshop (Web)</h3>
<ul>
<li>AI can change implementation, but pass criteria stay fixed in human specs</li>
<li>When requirements are ambiguous, the agent asks a human instead of guessing</li>
<li>Expanded regression suite from 98 to 196 tests, running on CI schedules</li>
</ul>
<p class="src"><a href="https://techblog.lycorp.co.jp/ko/ai-e2e-test-automation">techblog.lycorp.co.jp/ko/ai-e2e-test-automation</a></p>
</div>
</div>

- All three target web pages or APIs, so the agent works through existing tools like Playwright and pytest
- Buttons and state inside a game canvas cannot be queried or clicked that way. Games need their own interface

---

<!-- _class: divider -->

# 2. How It Works

## Separating hands and eyes, plus a two-tier testing model

---

###### 2. Architecture

# Agent loop: brain, hands, and eyes

<div class="duo">
<div class="side">
<img src="img/en/react-loop.svg" style="width:480px" alt="ReAct agent loop">
</div>
<div class="main">
<ul>
<li><strong>Brain (Thinking):</strong> the agent model inspects state and chooses the next step</li>
<li><strong>Hands (Tool):</strong> runtime access commands and screen touch/input commands</li>
<li><strong>Eyes (Observation):</strong> live game state values, UI tree, and screenshots</li>
</ul>
<p>Instead of guessing from source code alone, the agent sees the running game and acts on it directly.</p>
</div>
</div>

---

###### 2. Architecture

# System overview: Human ↔ Agent ↔ Device / Editor

![w:1020](img/en/architecture.svg)

- The agent turns a plain-language test request from a human into a structured scenario
- It sends commands one step at a time to the device or editor
- When actual results diverge from expectations, it classifies the failure
- If the cause is a script error or external interruption rather than a game bug, it recovers and fixes the scenario
- At the end, it writes a readable report for human review

---

<!-- _class: compact -->

###### 2. Architecture

# Two tiers: exploratory runs vs. scenario scripts

An AI agent can drive a game in two distinct modes.

| Dimension | Exploratory (observe and act) | Regression (run scenario script) |
|---|---|---|
| Flow | Repeat inspect → act → inspect at every step | AI writes the sequence ahead of time; runner executes it as written |
| Unexpected events | Adapts on the fly to unexpected popups or screens | Stops or fails on unhandled screens |
| Reproducibility | Agent decisions can vary across runs | Repeats the exact same steps on every build |
| Cost &amp; speed | Slow and expensive because the model reasons on every action | Fast and cheap with no per-step LLM inference |
| Frame-level input | Hard to hit inputs where a single frame changes the outcome | In-game code handles precise timing |
| Comparison | Probabilistic runs are hard to compare across builds | Deterministic runs make before/after comparisons straightforward |
| Best use | Exploring new features and mapping flows | Scheduled and per-build regression checks |

Both modes belong together: explore live to learn a flow, then lock that flow into a script for repeated runs.

---

###### 2. Architecture

# Why AI E2E if we already run scripts?

![w:1020](img/en/ai-e2e-loop.svg)

- Deterministic scripts execute the test; the AI translates requests into scripts, repairs them, and maintains them
- Based on run outcomes, the agent updates scenarios and working procedures to expand coverage over time
- Every run records what was done, what was expected, and what actually happened

---

###### 2. Architecture

# Primitive commands: keep only building blocks inside the build

<div class="vs">
<div class="col">
<div class="hd"><div class="nm">Read / Inspect Commands</div></div>
<div class="bd">
<p>Read game state from the same frame.</p>
<ul>
<li><strong>Game state:</strong> active screen, currencies, inventory, etc.</li>
<li><strong>Internal values:</strong> inspect service or object properties directly</li>
<li><strong>UI state:</strong> active flag, interactable state, text, occlusion check</li>
<li><strong>Screenshot:</strong> capture the frame together with its UI tree</li>
</ul>
</div>
</div>
<div class="col">
<div class="hd"><div class="nm">Action / Input Commands</div></div>
<div class="bd">
<p>Mirror real player interactions.</p>
<ul>
<li><strong>Tap:</strong> UI buttons and screen coordinates</li>
<li><strong>Select:</strong> dropdowns and tabs</li>
<li><strong>Type:</strong> input fields</li>
<li><strong>Scroll:</strong> scroll views</li>
<li><strong>Timing input:</strong> dedicated command for frame-precise timing inputs</li>
</ul>
</div>
</div>
</div>

- Keeping only atomic primitives inside the game binary minimizes rebuilds and maintenance cost
- Frame-precise timing inputs are the deliberate exception: placing a dedicated command in-build avoids agent-to-device round-trip latency

---

###### 2. Architecture

# Scenario structure (1): Step = composition of primitives

<div class="vs">
<div class="col">
<div class="hd"><div class="nm">Primitive Commands</div></div>
<div class="bd">
<p><strong>In-game code · requires rebuild on change</strong></p>
<ul>
<li><strong>Read:</strong> game state, internal values, UI state, screenshots</li>
<li><strong>Act:</strong> tap, select, type, scroll, touch</li>
</ul>
</div>
</div>
<div class="col">
<div class="hd"><div class="nm">Step (Example: Open Shop)</div></div>
<div class="bd">
<p><strong>External script · editable without rebuilding</strong></p>
<ol>
<li>Verify current screen is lobby</li>
<li>Tap the shop tab button</li>
<li>Select the item category</li>
<li>Wait until the item list finishes loading</li>
<li>Read shop screen state and current balance</li>
</ol>
</div>
</div>
</div>

- Common flows like navigating to the lobby, finishing the tutorial, or opening the shop become reusable Steps
- Because Steps live outside the binary, UI path or sequence changes do not require rebuilding the game

---

###### 2. Architecture

# Scenario structure (2): Scenario = composition of Steps

<div class="log">
<div class="hd">Complete tutorial, buy an item, and verify inventory (sample scenario)</div>
<table>
<tr><td class="ts">Setup</td><td><code>set-state:target=currency,gold=1000</code></td><td class="res muted">Set initial test currency</td></tr>
<tr><td class="ts"></td><td><code>complete-tutorial</code></td><td class="res muted">Finish tutorial and enter lobby</td></tr>
<tr><td class="ts">Purchase</td><td><code>open-shop:tab=consumables</code></td><td class="res muted">Open consumables tab in shop</td></tr>
<tr><td class="ts"></td><td><code>tap:path={ITEM_CARD}</code></td><td class="res muted">Select target item card</td></tr>
<tr><td class="ts"></td><td><code>tap:path={PURCHASE_BUTTON}</code></td><td class="res muted">Tap purchase button</td></tr>
<tr><td class="ts"></td><td><code>wait-until:condition=purchase-popup-closed</code></td><td class="res muted">Wait for purchase confirmation to close</td></tr>
<tr><td class="ts">Verify</td><td><code>open-inventory</code></td><td class="res muted">Open inventory screen</td></tr>
<tr><td class="ts"></td><td><code>expect:item=potion_small,count=1,gold=900</code></td><td class="res muted">Verify item count and remaining gold</td></tr>
<tr><td class="ts">Cleanup</td><td><code>tap:path={CONFIRM_BUTTON}</code></td><td class="res muted">Dismiss confirmation dialog</td></tr>
<tr><td class="ts"></td><td><code>return-home</code></td><td class="res muted">Return to lobby</td></tr>
</table>
</div>

- Combining Steps forms a complete E2E scenario
- When flow details change, edit the Step sequence or expectations without touching the build

---

<!-- _class: divider -->

# 3. Human-Like Input and Factual Records

## Input fidelity, transport, timelines, and anomaly capture

---

###### 3. Input & Transport

# Acting like a real player

- **Button occlusion check:** tap a button only if it is actually the topmost hit target at that screen position
  - If another overlay blocks a button, the test cannot click it either. That failure surfaces a real UI bug
- **Touch and drag:** virtual joysticks and swipes go through a virtual finger using the same pipeline as real touch input

![w:1020](img/en/virtual-finger.svg)

- **Developer autoplay hooks and direct internal method calls are forbidden**
  - Bypassing input paths hides bugs real players hit
  - Automated static checks block test code that calls forbidden paths

---

###### 3. Input & Transport

# How the agent connects to the game

![w:1020](img/en/connection.svg)

- The device app listens only after a tester enables the channel in its test menu; the PC runner initiates the connection
- **USB port forwarding:** links PC and device even when they are on different networks
- **Same-network TCP:** connects over the local network and authenticates with a code that rotates every time the channel opens
- **Editor:** runs on the same machine, exchanging commands and results via local file IPC

---

###### 3. Input & Transport

# Data exchanged between PC and device

| Message | Direction | Details |
|---|---|---|
| Auth | PC → Device | First message carries the session auth code; wrong codes drop the connection and pause new attempts briefly |
| Command &amp; result | PC → Device → PC | Single-line command in, single-line structured response out |
| Heartbeat | Device → PC | Periodic liveness signal along with the currently running step |
| Result files | Device → PC | Sends timeline reports and screenshots in small chunks |

- **Brief disconnects:** the PC runner reconnects automatically and fetches any missed results
- **Extended disconnects:** the device aborts the run and restores modified test state and settings

---

###### 3. Observation & Records

# Test timeline: record facts in chronological order

<div class="log">
<div class="hd">Shop purchase and inventory persistence check (sample run log)</div>
<table>
<tr><td class="ts">14:10:02</td><td><span class="tag">Check</span></td><td>Expected: initial test currency applied → gold 1000</td><td class="res">Met</td></tr>
<tr><td class="ts">14:10:05</td><td><span class="tag ui">Screen</span></td><td>Shop opened · Lobby closed</td><td class="res muted"></td></tr>
<tr><td class="ts">14:10:06</td><td><span class="tag">Check</span></td><td>Expected: consumables catalog loaded</td><td class="res">Met</td></tr>
<tr><td class="ts">14:10:08</td><td><span class="tag act">Tap</span></td><td>'Buy' button on item card</td><td class="res">Confirm popup opened</td></tr>
<tr><td class="ts">14:10:11</td><td><span class="tag">Check</span></td><td>Expected: gold 900 · inventory item +1</td><td class="res">Met</td></tr>
<tr><td class="ts">14:10:14</td><td><span class="tag">Check</span></td><td>Expected: item count persists after app restart</td><td class="res">Met</td></tr>
<tr><td class="ts">14:10:15</td><td><span class="tag step">Step</span></td><td>Shop purchase &amp; inventory check finished</td><td class="res">PASS</td></tr>
</table>
</div>

- Logs step start/end, expected vs. actual checks, every tap with its immediate screen transition, and anomalies
- The timeline never declares a bug; it only records facts. Diagnosis belongs to the agent and final verdict to a human

---

###### 3. Observation & Records

# Capturing anomalies beyond pass and fail

<div class="vs">
<div class="col">
<div class="hd"><div class="nm">Anomaly Triggers</div></div>
<div class="bd">
<ul>
<li>Error logs</li>
<li>Popups that open without an input action</li>
<li>Buttons blocked by another UI element</li>
<li>Steps running noticeably slower than usual</li>
<li>No screen or state change for a sustained period (stall)</li>
</ul>
</div>
</div>
<div class="col">
<div class="hd"><div class="nm">Example: Unexpected popup during settings check</div></div>
<div class="bd">
<ul>
<li>The scenario expected no popup, so it gets logged as an anomaly</li>
<li>If the notice is intentional under that state, update the scenario to handle it</li>
<li>If the popup should not appear there, escalate it as a game bug</li>
</ul>
</div>
</div>
</div>

---

###### 3. Observation & Records

# Timeline of an unexpected event

<div class="log">
<div class="hd">Unexpected notice popup during settings-and-restart flow (sample run log)</div>
<table>
<tr><td class="ts">15:20:11</td><td><span class="tag act">Tap</span></td><td>'Mute SFX' toggle on settings screen</td><td class="res muted">State updated</td></tr>
<tr><td class="ts">15:20:12</td><td><span class="tag act">Tap</span></td><td>'Save' button</td><td class="res muted">Saved indicator shown</td></tr>
<tr><td class="ts">15:20:18</td><td><span class="tag ui">Screen</span></td><td>Entered lobby after app restart</td><td class="res muted"></td></tr>
<tr><td class="ts">15:20:19</td><td><span class="tag ui">Screen</span></td><td>'Event Notice' popup opened</td><td class="res muted"></td></tr>
<tr><td class="ts">15:20:19</td><td><span class="tag err">Anomaly</span></td><td>Expected: no popup without user action</td><td class="res fail">Screenshot · UI state saved</td></tr>
<tr><td class="ts">15:20:24</td><td><span class="tag step">Step</span></td><td>Attempt to reopen settings menu</td><td class="res fail">FAIL</td></tr>
</table>
</div>

- Whenever an anomaly triggers, the runner bundles recent actions, game state, a screenshot, and the UI tree into an anomaly report
- That snapshot is what separates a real bug from valid behavior the scenario missed

---

###### 4. Diagnosis & Loop

# AI failure diagnosis and self-repair

![w:1020](img/en/diagnosis-flow.svg)

| Failure Category | Action |
|---|---|
| Scenario issue (moved button path, missing wait condition) | Patch the scenario and rerun immediately |
| Unexpected popup | Handle it from the paused state and continue |
| Transient exception (network hiccup, OS interrupt) | Log or retry based on context |
| **Suspected game defect** | **Report to a human** |

---

###### 4. Diagnosis & Loop

# Workflow (1): From specs and code to scenarios

![w:980](img/en/workflow-loop.svg)

- Setting clear expectations requires knowing both the design spec and the implementation. Reading code is optional, but it cuts trial and error
- **1. Set expectations:** the agent reviews specs and code, plays live, and checks screenshots; humans resolve ambiguous or conflicting rules
- **2. Write scenario:** the agent checks entry/exit conditions in code and composes Steps; humans clarify observed symptoms and expected behavior

---

###### 4. Diagnosis & Loop

# Workflow (2): Execution, reporting, and procedure updates

<div class="vs">
<div class="col">
<div class="hd"><div class="nm">3. Run &amp; Diagnose</div></div>
<div class="bd">
<ul>
<li>The agent runs scenarios and classifies failures</li>
<li>Scenario issues get fixed and rerun automatically</li>
<li>Only suspected game defects move to the report</li>
</ul>
</div>
</div>
<div class="col">
<div class="hd"><div class="nm">4. Report &amp; Verdict</div></div>
<div class="bd">
<ul>
<li>The agent lists expected vs. actual results alongside the source of each expectation</li>
<li>Humans make the final call on suspected bugs and ambiguous cases</li>
<li>Review focuses on gathered evidence instead of raw logs</li>
</ul>
</div>
</div>
</div>

<div class="box warn">
<strong>Procedure feedback loop</strong>
Every correction from a human and every failure pattern goes straight into the working procedure doc, so the next scenario run starts with that rule already in place.
</div>

---

###### Summary

# Takeaways

- Give the agent **hands** that act like a player and **eyes** that read same-frame state and screenshots
- Keep only atomic primitives inside the game build; move Steps and scenarios into external scripts
- Expand coverage through a loop: run → factual timeline → classify cause → update scenario and procedure docs → rerun

<div class="box">
<strong>Where humans stay in the loop</strong>
Humans resolve ambiguous specs, judge suspected bugs, and refine procedures; the agent handles repetitive execution and script maintenance.
</div>
