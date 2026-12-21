---
title: "Game AI E2E Test Automation Design Note: Giving Agents Hands and Eyes"
date: "2026-12-21"
description: "A design note on how to give AI agents input (hands) and same-frame observation (eyes) inside a game client, pairing exploratory runs with external regression scripts and a self-diagnosis loop."
open: false
type: article
---

This post is a design note covering the architecture and operating model of an AI-driven E2E test automation system for game clients. It does not publish measurements or benchmark claims.

On the web and API side, several teams have already published working AI E2E automation pipelines.

- [Naver D2's MAFT](https://d2.naver.com/helloworld/3088532) feeds API docs to a multi-agent pipeline that writes pytest code and opens pull requests. Across 6 APIs of the Noir search engine, it generated 60+ tests and caught 15+ bugs, though CI integration was held back over cost and code-style consistency.
- [Synapsoft's Kynapse team](https://www.synapsoft.co.kr/blog/38666/) wired Playwright's Planner, Generator, and Healer agents together to move a weekly regression pass previously run by 7 people into an automated pipeline. Parallel runs stalled browser sessions, so they shifted to sequential execution.
- [LY's Taiwan Giftshop team](https://techblog.lycorp.co.jp/ko/ai-e2e-test-automation) kept pass criteria locked to human-written specs even when AI edits test code, and made the agent ask a human instead of guessing on ambiguous cases. They automated 98 existing regression tests and expanded the suite to 196 running on CI schedules.

All three target web pages or APIs. Browsers expose a DOM that Playwright can query and click; APIs have HTTP contracts and pytest. Standard hands and eyes already exist for the agent.

## Why game E2E does not work like the web

Game clients sit in a different environment. E2E testing verifies a flow from start to finish the way a player experiences it, and games make external automation hard to attach.

UI and gameplay logic live inside one runtime, and buttons or popups do not sit in a standard DOM. The number of reachable game states is too large to list ahead of time. Randomness makes outcomes shift between runs, complicating both reproduction and assertions. When randomness is seeded, recording the seed lets the same seed and the same inputs reproduce the same run, but even then you still lack a reliable channel to see the screen and press buttons.

That is why most game verification still depends on people playing through builds manually. Repeating one flow across option combinations, setting up hard-to-reach currencies or progression states, and running the same regression checklist on every build are expensive manual work. Even if you write traditional test scripts, UI layouts and flows change often enough that script maintenance quickly becomes a second job.

Coding agents can already edit game source code. What they lack is a way to launch the game, press through the flow, and check whether their change actually works.

## Giving the agent hands and eyes

What the agent needs is a direct channel to observe and drive the running game. Mapped to a ReAct loop, the roles split into three parts:

- Brain (Thinking): the agent model reads the current state and picks the next action.
- Hands (Tool): runtime access commands and screen touch or input commands.
- Eyes (Observation): live game state values, the UI tree, and screenshots.

```mermaid
flowchart LR
    Q[Test Request] --> T[Brain: Agent Model]
    T -->|Action| H[Hands: Runtime & Input Commands]
    H --> G[Game Device / Editor]
    G -->|Observation: State, UI Tree, Screenshot| T
    T -->|Finish| R[Test Report]
```

I ran into the same pattern in my [unity-cli-bridge benchmark](/posts/unity/unity-cli-bridge-benchmark). On scene tasks, most of the gap between tools came down to whether the tool's read output already included the state the agent needed. When that state was missing, the agent started grepping raw scene YAML by hand, and both time and cost multiplied.

The "eyes" in game E2E behave the same way. If you hand the agent screenshots alone, it has to guess whether a button is interactable, whether an invisible panel is blocking it, or whether an internal counter changed. If you expose internal state alone, it misses broken layouts and unexpected popups. Reading game state, internal object values, UI active and occlusion flags, screenshots, and the UI tree from the same frame is what keeps the agent from guessing blind.

At the system level, three actors interact: the human, the agent, and the device or editor.

```mermaid
flowchart LR
    H[Human<br/>Plain-text request & final verdict] -->|Request| A[Agent<br/>Scenario authoring, execution, diagnosis]
    A -->|Report| H
    A -->|Commands step by step| D[Device / Editor<br/>In-build test code]
    D -->|Results & screenshots| A
```

A human asks for a test in plain text. The agent turns that request into a scenario and sends commands one step at a time to the device or editor. When actual behavior diverges from expectations, the agent classifies the cause, fixes scenario errors on its own, and hands suspected game defects to the human in a report.

## Two tiers: exploration and regression

An agent drives the game in two modes. Exploratory mode inspects the game and reasons on every step. Regression mode runs a pre-written scenario script straight through a deterministic runner.

| Dimension | Exploratory (observe and act) | Regression (scenario script) |
|---|---|---|
| Flow | Repeat inspect -> act -> inspect on every step | AI writes the sequence ahead of time; runner executes it as written |
| Unexpected events | Adapts on the fly to unexpected popups or screens | Stops or fails on unhandled screens |
| Reproducibility | Agent choices can vary across runs | Repeats the exact same steps on every build |
| Cost and speed | Slow and expensive due to per-step model inference | Fast and cheap with no per-step LLM inference |
| Frame-level input | Hard to land inputs where a single frame changes the result | In-game code handles precise timing |
| Comparison | Probabilistic runs are hard to compare across builds | Deterministic runs make before/after comparisons straightforward |
| Primary use | Learning new features and mapping flows | Per-build and scheduled regression checks |

Both modes work together. When facing a new feature or unfamiliar screen, the agent explores live to map the flow. Once the flow is clear, it locks that sequence into a scenario script so future builds replay it deterministically without LLM calls on every tap.

The deterministic runner executes the script. The AI reads test requests, writes new scripts, repairs broken ones after UI updates, and maintains the suite. That targets the maintenance cost that usually stalls scripted E2E suites.

## Primitives inside the build, composition outside

Changing code inside a game binary means recompiling and repackaging. If test flows and screen sequences live inside the game build, moving one button forces a rebuild just to update a test.

The boundary therefore stays strict. Inside the game build, keep only atomic primitive commands that rarely change.

- Read commands: game state such as current screen, currencies, and inventory; internal service or object properties; UI state including active flag, interactability, text, and occlusion; screenshots captured alongside the UI tree. All of these read from the same frame.
- Action commands: button tap, coordinate touch, dropdown or tab selection, text input, and scroll view movement.

There is one deliberate exception: inputs that require frame-precise timing. Any action where a single frame changes the outcome cannot survive round-trip latency between a PC agent and a device. Those timing inputs get a dedicated command inside the build, while all flow composition stays outside.

Outside the build, primitives combine in two layers.

1. Step: a reusable sequence of primitives for a common flow. An "open shop" Step might verify the lobby screen, tap the shop tab, pick a category, wait until the catalog loads, and read the player's balance.
2. Scenario: a full E2E test built by chaining Steps together.

A scenario that completes the tutorial, buys an item from the shop, and verifies the inventory looks roughly like this:

```text
# Setup
set-state:target=currency,gold=1000
complete-tutorial

# Purchase
open-shop:tab=consumables
tap:path={ITEM_CARD}
tap:path={PURCHASE_BUTTON}
wait-until:condition=purchase-popup-closed

# Verify
open-inventory
expect:item=potion_small,count=1,gold=900

# Cleanup
tap:path={CONFIRM_BUTTON}
return-home
```

Both Steps and scenarios are external script files. When UI paths, wait conditions, or target items change, you edit the script and rerun against the same build.

## Acting like a player

Calling internal game functions directly or enabling a developer autoplay hook makes tests pass faster, but a test that bypasses the real input path misses bugs real players hit.

Input handling enforces three rules.

First, button taps check occlusion. Instead of invoking a button's click callback directly, the command checks whether that button is actually the topmost hit target at the tap coordinates. If a transparent overlay or stray popup covers the button, the test fails to click it, turning that failure into a real UI bug signal.

Second, touches and drags go through a virtual finger. Multi-frame inputs like virtual joystick movement or swipes generate per-frame down, move, hold, and up coordinates, convert them into platform touch events (MotionEvent on Android, UITouch on iOS, Unity Touch at the simulator entry point in the editor), and inject them into the real touch pipeline. The game logic cannot tell a virtual finger apart from a human one.

Third, developer autoplay hooks and direct internal method calls are prohibited. Writing that down in a guideline is not enough because both humans and agents reach for shortcuts when stuck, so automated static checks block test code that calls forbidden paths.

## Connecting the agent to devices and the editor

The agent invokes a PC runner from the terminal, and the runner connects to the game target. The transport depends on whether the target is a physical device or the editor.

A device app does not open a port until a tester enables the channel from its test menu. Once enabled, the app listens and the PC runner connects in. When the PC and device are on different networks, USB port forwarding bridges them; on the same network, the runner connects directly over TCP. Authentication uses a code that rotates every time the test channel opens, sent in the first message. If the code is wrong, the device drops the connection and briefly blocks new attempts. For the editor running on the same PC, commands and responses travel through local file IPC instead of a socket.

Four message types move across the link during a device run.

| Message | Direction | Role |
|---|---|---|
| Auth | PC -> Device | First message carries the session code; mismatch drops the connection and pauses new attempts briefly |
| Command and result | PC -> Device -> PC | Single-line command in, single-line structured result out |
| Heartbeat | Device -> PC | Periodic liveness signal with the currently running step |
| Result files | Device -> PC | Transfers timeline reports and screenshots in small chunks |

If the connection drops briefly, the PC runner reconnects and retrieves missed results. If it stays disconnected too long, the device aborts the run and restores any test state and settings it modified, so an interrupted test does not leave the device in a broken state.

## Factual timelines and anomaly capture

Every run writes a chronological timeline covering step start and end, expected vs. actual checks, taps with the screen transitions that followed, and anomalies.

A passing shop purchase run reads roughly like this:

```text
14:10:02 [Check]  Expected: initial test currency applied -> gold 1000     Met
14:10:05 [Screen] Shop opened / Lobby closed
14:10:06 [Check]  Expected: consumables catalog loaded                     Met
14:10:08 [Tap]    'Buy' button on item card                                Confirm popup opened
14:10:11 [Check]  Expected: gold 900 / inventory item +1                   Met
14:10:14 [Check]  Expected: item count persists after app restart          Met
14:10:15 [Step]   Shop purchase and inventory check finished               PASS
```

One rule stays fixed: the timeline never declares a bug. It logs facts only. Deciding whether something is a game defect or a stale scenario happens later during agent diagnosis and human review.

Recording only pass or fail hides problems that occur along the way even when a test happens to finish. Separate anomaly triggers run throughout the session:

- Error logs
- A popup opening without any input action
- A button blocked by another UI element
- A step taking noticeably longer than usual
- No screen or state change for a sustained period (stall)

Suppose a scenario mutes SFX in settings, saves, restarts the app, and checks that the setting persisted, but an unexpected notice popup appears upon re-entering the lobby:

```text
15:20:11 [Tap]     'Mute SFX' toggle on settings screen                    State updated
15:20:12 [Tap]     'Save' button                                           Saved indicator shown
15:20:18 [Screen]  Entered lobby after app restart
15:20:19 [Screen]  'Event Notice' popup opened
15:20:19 [Anomaly] Expected: no popup without user action                  Screenshot & UI state saved
15:20:24 [Step]    Attempt to reopen settings menu                         FAIL
```

When an anomaly fires, the runner bundles recent actions, live game state, a screenshot, and the UI tree into an anomaly snapshot. That bundle is what separates "a valid notice popup the scenario forgot to close" from "a popup that should never appear in this state."

## Failure classification and self-repair

When a scenario fails, the agent does not immediately page a human. It checks which step failed, inspects the recent actions in the timeline alongside the UI state, screenshot, and error logs from that moment, and sorts the failure into four buckets.

```mermaid
flowchart LR
    F[Locate Failed Step] --> L[Check Recent Timeline Actions]
    L --> S[Inspect UI, Screenshot & Logs]
    S --> C[Classify Cause]
    C -->|Scenario issue / popup / transient| X[Fix & Rerun]
    X --> F
    C -->|Suspected game defect| H[Report to Human]
```

- Scenario issue: a moved button path or missing wait condition. Patch the scenario and rerun right away.
- Unexpected popup: dismiss or handle it from the paused state and continue. If it is valid behavior, fold it into the scenario.
- Transient exception: a network hiccup or OS interruption. Log it or retry based on context.
- Suspected game defect: actual game behavior diverges from expectations with no script or environment fault. Escalate to a human.

## From specs to reports, and the procedure feedback loop

Upstream from execution, the main bottleneck is deciding what counts as a pass. Setting expectations requires knowing both the design spec and the implementation. An agent can write scenarios without reading game code, but checking entry and exit conditions in code cuts down trial and error.

The full workflow runs across four stages with clear handoffs between the agent and a human.

```mermaid
flowchart LR
    S1[1. Set Expectations<br/>Specs, code, live play] --> S2[2. Write Scenario<br/>Compose Steps]
    S2 --> S3[3. Run & Diagnose<br/>Classify failures]
    S3 --> S4[4. Report & Verdict<br/>Expected vs actual & source]
    S3 -. Fix scenario .-> S2
    S4 -. Record feedback & failures .-> P[Procedure Doc]
    P -. Apply to next run .-> S1
```

1. Set expectations: the agent reads specs and code, plays live, and checks screenshots. When documents conflict or leave gaps, the agent asks a human instead of guessing, mirroring the same rule LY's Giftshop team used to keep pass criteria anchored to human specs.
2. Write scenario: the agent verifies entry and exit conditions in code and chains Steps together. For bug reproduction requests, a human answers with observed symptoms and expected behavior.
3. Run and diagnose: the agent executes the scenario and classifies failures. Scenario problems get fixed and rerun automatically; suspected game defects move to the report.
4. Report and verdict: the agent lists expected vs. actual results alongside the spec or code source behind each expectation. Humans review only the suspected defects and ambiguous cases instead of digging through raw logs.

Human corrections and new failure patterns go straight into the working procedure document. If a screen needs to wait for a transition animation to settle, or a specific popup is expected on first lobby entry, recording that rule immediately means the next scenario run starts with it already in place.

In this setup, the agent takes over repetitive runs and broken-script maintenance. Humans keep the parts that require judgment: resolving ambiguous specs and making the final call on suspected bugs.
