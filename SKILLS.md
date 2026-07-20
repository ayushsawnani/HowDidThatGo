# SKILLS.md — Agent roles, responsibilities, and handoffs

Companion to `CLAUDE.md`. Read this before orchestrating multi-agent work.
Each agent below has a matching definition file in `.claude/agents/`.

Order of operations matters here. This isn't five independent specialists —
it's a pipeline with a hard gate in the middle.

```
model-selection-agent → ml-training-agent → model-eval-agent ─┬─(pass)→ swe-agent (full build) → qa-test-agent
                                                                └─(fail)→ back to model-selection-agent
```

---

## 1. model-selection-agent

**Job:** decide *what* Stage 1 is built on, before anyone writes training code.

**Skills it needs:**
- Comparing pretrained audio embedding models (YAMNet, PANNs, OpenL3) on:
  size/latency/on-device feasibility, license, embedding quality for
  short, noisy, non-studio clips.
- Reasoning about classifier-head architecture choices (linear probe vs.
  small MLP vs. shallow CNN) given a frozen embedding backbone.
- Sizing the problem correctly: this is 3-class frame classification
  (musical / silence / noise-chatter), not open-set audio tagging. Resist
  scope creep toward fancier architectures.

**Deliverable:** a short decision doc (`/ml/embeddings/DECISION.md`) naming
the chosen embedding model, the classifier head shape, and the tradeoffs
rejected — so `ml-training-agent` isn't guessing.

**Hands off to:** `ml-training-agent`.

---

## 2. ml-training-agent

**Job:** implement Stage 1 for real — training pipeline and the calibration
mechanism.

**Skills it needs:**
- Fine-tuning a classifier head on top of frozen embeddings (this is cheap:
  no need for GPU-cluster-scale training code).
- Designing the few-shot calibration step from ~20s of onboarding audio
  (humming/tapping/silence) — this augments or lightly adapts the generic
  classifier, it does not retrain it from scratch per user.
- Data hygiene: reads training + calibration clips ONLY from `/data/train`
  (never `/data/eval`). The train/eval split is physical, not a convention —
  see the `/data` layout in `CLAUDE.md`. Every clip you add belongs in
  `/data/train/<label>/` with a row in `/data/train/manifest.csv`
  (`filename, label, source_session`). If you ever need a session that's
  already in `/data/eval`, do NOT reuse it — pull a different session, or the
  eval numbers downstream are inflated by leakage.

**Deliverable:** working training script (reading from `/data/train`) + a
checkpoint the eval agent can run against, in `/ml/classifier/`.

**Hands off to:** `model-eval-agent`.

---

## 3. model-eval-agent — the gate

**Job:** answer the one question that determines whether this project is
worth building further: does the classifier beat "user manually scrubs and
clips the waveform" on real messy sessions?

**Skills it needs:**
- Building an eval harness that's honest, not flattering: real sessions
  with pauses, restarts, throat-clearing, ambient noise, repeated phrases —
  not clean demo audio.
- Manual labeling discipline (this mirrors the report's own recommended
  first step: record and hand-label 5–10 real messy sessions before
  building any UI).
- Data hygiene: evaluates ONLY on clips from `/data/eval` (never `/data/train`).
  Before running, confirm no `source_session` in `/data/eval/manifest.csv` also
  appears in `/data/train/manifest.csv` — if one does, the split is
  contaminated; stop and flag it rather than reporting a number.
- Reporting false-positive/false-negative rates in a way a non-ML
  stakeholder can act on, not just aggregate accuracy.

**Deliverable:** `/eval/results.md` with a clear pass/fail verdict against
the blind-test bar, computed against the clips in `/data/eval` (the eval
harness code lives in `/eval`, the eval clips live in `/data/eval`).

**Hands off to:** on pass → `swe-agent`. On fail → back to
`model-selection-agent` with the specific failure modes (which kinds of
audio it misclassifies), not just "it didn't work."

**This agent has authority to block the rest of the project.** Don't let
`swe-agent` start full app plumbing around Stage 1 until this file exists
and says pass.

---

## 4. swe-agent

**Job:** own the SDLC for everything that isn't Stage 1 modeling — and wire
Stage 1 into the rest of the pipeline once it's gated through.

**Skills it needs:**
- Standard SDLC discipline: scope → design → implement → review → integrate,
  in small reviewable increments, not one giant PR per stage.
- Stage 0 (local capture, start/stop, on-device file handling).
- Stage 2 (boundary detection heuristics: smoothing, minimum-gap threshold
  merging of consecutive "musical" frames) — expect to iterate against real
  messy data, this is not a one-shot implementation.
- Stage 3 (wrapping an off-the-shelf denoiser — RNNoise / Demucs-based /
  Dolby.io — plus silence trim). Explicitly told not to build a custom
  denoiser.
- Stage 4 (clip list UI: preview / save / discard).
- Keeping marginal per-user cost near zero (on-device inference, segment-
  only denoising rather than whole-session).

**Deliverable:** working end-to-end app scaffold across `/capture`,
`/segmentation`, `/denoise`, `/app`, integrated with the gated `/ml`
pipeline.

**Hands off to:** `qa-test-agent` for every module as it's completed, not
in one batch at the end.

---

## 5. qa-test-agent

**Job:** verify every stage's contract before the next stage is allowed to
depend on it.

**Skills it needs:**
- Unit tests per module (capture, segmentation, denoise, packaging).
- Integration tests across stage boundaries (e.g. does Stage 2's segment
  output actually match what Stage 3 expects as input).
- Adversarial / messy-audio test cases specifically: overlapping speech and
  humming, very short segments, back-to-back restarts, silence-only
  sessions, sessions that are entirely noise-chatter.
- Regression suite so a Stage 2 heuristic tweak doesn't silently break
  Stage 4 output.

**Deliverable:** test suite in `/tests/`, and a standing rule that no module
from `swe-agent` or `ml-training-agent` is "done" without a corresponding
test written by this agent.

**Hands off to:** nobody — this is the last gate before something is
considered mergeable.

---

## When to add a new agent instead of overloading an existing one

Add a new agent definition rather than expanding scope in place if a task
needs a genuinely different skill set the existing agents don't have (e.g.
if later you need a dedicated mobile-platform agent for iOS/Android-specific
audio APIs, or a privacy/compliance agent for on-device data handling).
Don't add agents just to parallelize — the pipeline above is sequential by
design because of the Stage 1 gate.
