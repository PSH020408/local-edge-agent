# How the thinking went

Author: PARK, SEHO

This is the line of reasoning behind the project: the question I started each stage with, what I expected, what
the experiment showed, what I concluded and how I made up for the weak point. The code shows *what* was built;
this file is about *why* it was built that way and how one finding led to the next. Dated details are in
[devlog.md](devlog.md), the reviews in [reviews.md](reviews.md), the manual in [manual.md](manual.md).

---

## The starting question

An LLM on its own is a text predictor. It cannot read the clock, open a file or guarantee a sum. A cloud
assistant hides this behind a large model and a data centre. I wanted to know how far a laptop gets with small
local models, if the model is surrounded by code that does the exact work. That became the one rule the whole
project follows:

> **A model explains, code decides.** The model understands the question and writes the answer; tools compute,
> code checks every number, and a rule written in code beats a rule written in a prompt.

Every stage below either tested this rule or found where it had to be extended.

---

## Stages 0-2: does a tool beat a bigger model? (10-29 to 11-01)

- **Question.** Is a 14B model worth it on a 24 GB Mac, and what do tools change?
- **Experiment.** Speed per model (8B 43 tokens/s, 14B 25.5), then the same question to a plain model and to the
  agent: "What time is it, and 1847 × 293 / 3 exactly?"
- **What happened.** The plain model could not know the time however long it reasoned, and spent hundreds of
  tokens re-checking a multiplication. The agent made two tool calls in one step.
- **Conclusion.** The value of a tool is a new capability, not only speed. On this machine, context headroom
  matters as much as model size, so 14B (not 32B) is the ceiling.
- **Compensation.** Calculator without `eval` (syntax tree, whitelisted operators), unit-aware calculation with a
  dimension check, a step limit, and tool output formatted before the model sees it.

## Stage 3: giving a text model eyes (to 11-05)

- **Question.** The main models are text only. Can a separate vision model, called as a tool, make the agent read
  images reliably?
- **What happened.** Small text was misread in the full view; zooming helped only when the zoom had a printed
  target; zooming *everything* broke counting and humour ("one fish"). The 8B model skipped parts of questions
  even when the prompt said not to.
- **Conclusion.** Reading once is a guess. Reading twice at two zoom levels and comparing in code turns it into a
  measured result, and disagreement must be shown, not hidden.
- **Compensation.** An image question planner: the plan is forced into a JSON schema, each part gets its own vision
  call, completeness is checked by code. A one-command test set, because tuning on two cases broke four others.
- **A result against my expectation (Run 24).** A profile that spent 3-4 times more calls (second looks, votes,
  a thinking vision model) was *less* accurate. Two looks that agree can both be wrong. Extra checks help only if
  they test something independent.

## Stages 4-6: documents, and why holdouts matter (11-06 to 11-16)

- **Question.** Can it answer from lecture slides, papers and financial reports, with a page cited for every claim?
- **What happened.** Lecture slides went well (76% on unseen slides). The first holdout of research papers fell to
  **38%**. The reader did not misread; it could not *find*: an index of page titles fails when a page is 5,000
  characters of a paper. Worse, the model then said "not in the document", an answer that looks safe and is wrong.
- **Conclusion.** A development set flatters. Only unseen documents, with the code frozen and run once, tell the
  truth. And a hallucination check needs a counterpart that catches false "not covered" answers.
- **Compensation.** Search by passage instead of page: 38% → 62.5% → 74% over three more holdouts. Equations read
  from two crops and compared (26 of 28 exact, none wrong); tables and statements checked by code (assets =
  liabilities + equity); arithmetic always recomputed by code. Tables went from 48% to 87%.
- **A habit formed here.** Predictions written down *before* a run, and a single-case drop counted only when
  repeats confirm it, because the same code gives different answers between runs.

## The turn: from a document agent to an edge agent (11-16)

- **Why I changed direction.** Reading more document types would mostly repeat what cloud assistants already do.
  The laptop itself has a battery, a power controller, heterogeneous cores, a Wi-Fi radio and a hard memory limit.
  Using those turns the project toward my field: embedded systems, wireless communication and control.
- **What stayed.** The method. Predictions before runs, held-out data for every fitted model, numbers in answers
  checked against measurements.
- **What I dropped on purpose.** Data over sound or light, acoustic ranging, motion recognition: they produce data
  but solve no user's problem.

## Stage 7: the Mac as an embedded device (11-16 to 11-17)

- **Question.** Can the agent diagnose the machine it runs on, from its own sensors, within a time and energy
  budget, like firmware would?
- **Design choice.** Every reading in one fixed format (name, value, unit, time, quality), like a register map.
  Background sampling on the efficiency cores; dense capture only while a diagnosis runs.
- **What went wrong, and what each failure taught:**

  | Run | What happened | Conclusion |
  |---|---|---|
  | Slow Run 45 | The GPU sat at its lowest clocks for hours; found only afterwards | A long job needs a power-on self test: a speed check that stops the run |
  | D1 | No usable answer: the model tag pointed to a thinking model that wrote out its reasoning | A model name is not a fixed thing; check it by digest |
  | D2 | macOS said "AC attached" while 0 W came in | Trust the physical measurement over a status flag |
  | D3 | "Charger too weak" with 72 of 100 W in use | A threshold needs a reference (the adapter's rating); the cause was the 90% charge limit |
  | D4 | A term list in the prompt added wrong remarks | A prompt is also an input: give the model only what the case needs |
  | E1-E3 | Energy per job unreadable on battery | Find the source's own update rate first (the battery registry publishes once a minute) |
  | D6 | A memory shortage blamed on other apps | The agent's own models were the cause: a monitor is part of what it measures |
  | In use | "Transfer speeds are fine" although nothing measured them | "No problem found" is only as wide as what was measured |

- **Measured, not assumed.** Generating a token is bound by memory bandwidth (about 230 of 273 GB/s), so High Power
  mode gives no speed for LLM work. A PI controller paces training to a power target (mean within 0.1 W).

## Stage 8: what the Wi-Fi can actually carry (11-18 to 11-21)

- **Question.** The Wi-Fi menu shows bars. I wanted to know, at a given spot, which network to use and whether a
  game, a call or 4K will work, and why it fails when it does.
- **First attempt, and the professor's review.** I started from signal strength and a wall model. The review
  pointed out that RSSI is a vendor-defined value (macOS gives dBm, uncalibrated), that SINR matters, not only
  SNR, and that walls cannot be known from a laptop: go by what the receiver measures. The wall model also failed
  its own gate (12-14 dB error). I moved to measured maps and comparisons on one source only.
- **SINR surprised me.** Counting the neighbouring router on the same channel as noise gave about 0 dB, yet the Mac
  used 256-QAM. The routers take turns (CSMA/CA) instead of interfering. Rule adopted from 802.11's CCA level:
  above -82 dBm they share airtime, below it they add to the noise.
- **The signal is not the experience.** In my own room the signal was excellent (-46 dBm, 256-QAM), yet in League
  of Legends the ping jumped from 10-15 ms to 40-50 ms now and then. The old rule (median against 40 ms) saw
  nothing wrong. I changed the metric to what a player feels: a jump of 20 ms over the *usual* ping, and the share
  of pings that arrive late.
- **Finding the cause by elimination.** My first guess was Handoff (the phone's apps appearing on the Mac). Instead
  of trusting the guess, each Continuity feature was switched on alone (C1, twice), then six real matches were
  played (G1). Only AirDrop set to "Everyone" mattered: 13-26% of pings late, router p99 87 ms; with it off, 0% and
  4 ms. Handoff, widgets and AirPlay: no effect. The advice became one line: "turn off AirDrop".
- **Plain words first.** The first connection card was full of MCS and SINR. For a non-engineer it was noise, so
  the default card says "signal good, 1 in 4 pings late, games may stutter, here is why"; the radio chain stays
  behind `자세히` (in detail).

## Review 2: why build this, and why an LLM? (11-23)

- **The challenge.** "The Wi-Fi menu already ranks networks." "A classifier could decide this."
- **My honest answer.** In the network agent the LLM does not decide; rules from experiments and published
  requirements do, and they routed 15 of 15 questions in the final run. The model explains. A classifier has no
  labelled data to learn from here (fifty places, six games).
- **What the review made me add.** The LLM earns its place across the whole assistant (papers with citations,
  equations from images, worded engineering problems), but one large model for everything is wasteful on a
  laptop. So the work was split into tiers, each job going to the lightest tier that passed its tests: code and
  rules → 1.7B router → 4B device answers → 8B general → 8B vision → 14B documents. Experiment L1 is planned to
  test whether even the 4B earns its place in network answers.

## Model per question, and a result I had not expected (11-23 to 11-29)

- **Idea.** Judge a question in code before any model runs (many quantities, several parts, "derive" or
  "compare" → heavy) and send it to 8B or 14B; redo it on 14B if 8B gives up.
- **Q1.** Accuracy matched 14B (15 of 18 against 8B's 12), but the choice was the *slowest* of the three (178 s
  against 112 s). The two models did not fit in memory together, so every switch reloaded one (about 15 s).
- **Checked, not assumed.** `ollama ps` after loading both showed only the 14B.
- **Compensation and Q1b.** A light question goes to the 14B when it is the one already loaded: 122 s, two loads
  instead of six, same accuracy.
- **What I take from it.** The idea is sound, but its value depends on the hardware: on 24 GB it helps sessions of
  short questions and catches empty answers; on a Mac with more memory it would pay off fully, which I have not
  tested. Three questions failed with both models, which points at the calculation tools, not at model size.

## The front door (11-23)

Typing `python main.py` and waiting for a model to load is a developer's interface. `edge` opens a menu of six
modes; choosing one skips routing and loads that mode's models while the user types. A Korean question typed
straight at the zsh prompt also works, and a file dragged onto the terminal is copied into the project's inbox so
the sandboxed tools can read it.

---

## The patterns that kept coming back

1. **Rules in code hold; rules in prompts are suggestions.** Seen in images, documents, the device agent and the
   network agent. Every rule that matters ended up in code ([guardrails.md](guardrails.md)).
2. **More checking is not better checking.** A check helps only if it is independent of what it checks.
3. **A development set flatters; a holdout tells the truth.** Every fitted or tuned part was tested on data it had
   not seen, and the gap is reported.
4. **Measure the source before trusting it.** Update rates, calibration, status flags against physical readings.
5. **Write the prediction before the run.** Several of mine were wrong, which is the point.
6. **Say what was not measured.** An answer is never wider than its evidence.

## Where it stops for now, and what comes next

Stopped after Stage 8 on 2026-11-30 for final exams; the rest continues after graduation.

| Next | Why it matters |
|---|---|
| Stage 9: iPhone client (Shortcuts, Siri) and a battery-time model fitted on the discharge sessions logged since 11-16 | The edge picture is incomplete without the client node; the battery data has been collecting all along |
| Experiment L1 | Tests my own claim that the small model adds something to the network answers |
| Calculation tools | Three engineering questions failed with both 8B and 14B in Q1 (units, dB, efficiency) |
| A second home | Every Wi-Fi threshold comes from one home, one player and one game |
| A new coverage walk | The door-path model (3-4 dB) was proposed after the walks it fits; a new walk is its real test |
