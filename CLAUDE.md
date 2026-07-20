# CLAUDE.md — Idea Capture (working title)

This file is loaded by Claude Code on every session in this repo. It is the
single source of truth for what this project is, how it's structured, and
how the subagents in `.claude/agents/` should be used to build it.

## What this project is

A mobile app for musicians: tap start, hum/play/talk freely into your phone
for up to ~10-15 min, tap stop. The app finds the "musical ideas" buried in
that raw session, cleans them up, and presents them as short labeled clips
(`Idea 1 — 0:04–0:19`) the user can preview, save, or discard.

Nothing is "always on." Capture is session-based and local until the user
chooses to save.

## Pipeline (do not deviate without discussion)

| Stage | Name | What happens | Nature |
|---|---|---|---|
| 0 | Session Capture | Local raw audio recording, start→stop, one file on-device | Plumbing |
| 1 | Frame-level Classification | Sliding 1–2s window, mel-spectrogram → pretrained audio embedding (YAMNet / PANNs / OpenL3) → lightweight fine-tuned classifier head → `musical / silence / noise-chatter` per frame | **Core ML — the only real model work** |
| 2 | Boundary Detection / Segmentation | Merge consecutive "musical" frames into segments via smoothing + minimum-gap threshold | Signal processing / heuristics, not ML |
| 3 | Denoising | Per-segment noise removal (RNNoise / Demucs-based / Dolby.io) + silence trim | Off-the-shelf, do not build from scratch |
| 4 | Packaging / Output | Labeled clip list for preview/save/discard | Plumbing |

**Key architectural decision:** we are not building "a model that understands
music." We are fine-tuning a classifier head on top of a frozen pretrained
audio embedding model. This is an audio event classification problem, not a
transcription or generative problem. Keep it scoped this way.

## Per-user calibration

Onboarding asks the user to record ~20 seconds: humming, tapping, silence.
This is NOT training a model from scratch — it's collecting reference
embeddings so the Stage 1 classifier head calibrates to this user's specific
voice/tapping timbre vs. generic noise. Treat this as a small few-shot
calibration step, not a training pipeline.

## The thing that determines whether we build this at all

Before any UI work: does a pretrained embedding + simple classifier head beat
"user just scrubs the raw waveform and clips it themselves" in a blind test,
on **real messy sessions** (pauses, restarts, throat-clearing, ambient
noise) — not clean studio demos?

This is a gate, not a nice-to-have. See `model-eval-agent` below. Do not let
the SWE or QA agents start building app UI or infra around Stage 1 until
this gate has a documented pass/fail result in `/eval/results.md`.

## Repo layout (target)

```
/capture/        # Stage 0 — on-device recording
/ml/
  /embeddings/    # pretrained model wrappers (YAMNet/PANNs/OpenL3)
  /classifier/    # fine-tuned classifier head, training + inference CODE
  /calibration/   # onboarding few-shot calibration logic
/segmentation/    # Stage 2 — boundary detection heuristics
/denoise/         # Stage 3 — wraps chosen off-the-shelf denoiser
/app/             # mobile app shell, Stage 4 UI (preview/save/discard)
/data/            # labeled audio DATA — the physical train/eval split (see below)
  /train/         # training + calibration clips ONLY — ml-training-agent's world
    /musical/
    /silence/
    /noise-chatter/
    manifest.csv  # filename, label, source_session
  /eval/          # eval-only clips ONLY — model-eval-agent's world
    /musical/
    /silence/
    /noise-chatter/
    manifest.csv  # filename, label, source_session
/eval/            # eval HARNESS + results.md (reads data from /data/eval, never /data/train)
/tests/           # unit + integration tests
```

### Why `/data/train` and `/data/eval` are separate top-level folders

This split is the data-hygiene rule made physical. Calibration/training data and
eval data must never overlap, or `model-eval-agent`'s pass/fail verdict is
meaningless — you'd be grading the classifier on audio it was tuned on. If
everything lived under one `training/` folder it would be easy to accidentally
eval on something you trained on; keeping them physically separate from the
start makes that mistake harder to make. Note the distinction from `/ml`, which
holds *code*: `/data` holds *labeled clips*, `/ml/classifier` and `/eval` hold
the scripts that consume them.

Rules for filling `/data`:

- Clips are short (1–2s, matching the Stage 1 frame window), not full raw
  sessions — you slice messy recordings into individual labeled frames, you
  don't drop whole `.wav` sessions in.
- Pull `/data/eval` clips from **different recording sessions** than `/data/train`
  clips — not just different clips from the same session — or you leak
  session-specific noise characteristics across the split.
- The per-folder `manifest.csv` (`filename, label, source_session`) is the
  audit trail: once sessions are sliced into many small clips, folder membership
  alone is hard to check. `source_session` is what lets you prove no session
  appears on both sides of the split.

## Subagents

Defined in `.claude/agents/`. Invoke by name (e.g. "use the model-selection
agent to compare YAMNet vs PANNs for our latency budget") or let the main
session delegate automatically based on task type. Full responsibilities
and handoffs are in `SKILLS.md` — read that before orchestrating multi-agent
work.

- `model-selection-agent` — chooses embedding model + classifier head
  architecture, justifies against constraints (on-device, latency, size).
- `model-eval-agent` — builds the eval harness, runs the go/no-go gate
  described above, owns `/eval/`.
- `ml-training-agent` — implements and trains the classifier head + the
  per-user calibration mechanism.
- `swe-agent` — owns SDLC for everything else: repo scaffolding, Stage 0/2/3
  plumbing, mobile app shell, integration between stages.
- `qa-test-agent` — unit/integration tests, adversarial/messy-audio test
  cases, regression suite, verifies each stage's contract before it's wired
  into the next.

## Working agreements

- Don't skip the Stage 1 go/no-go gate to get to "something demoable."
  A demoable pipeline built on an unvalidated classifier is worse than no
  demo — it's next Tuesday's rewrite.
- Stage 2 boundary detection will need real tuning against messy data
  (people trail off, restart, repeat phrases). Don't treat it as solved
  signal processing on the first pass — budget iteration.
- Stage 3 (denoising) is explicitly off-the-shelf. Do not let any agent
  propose building a custom denoiser.
- Every new module gets a test written by `qa-test-agent` before it's
  considered done, not after.
- Training/calibration data lives ONLY in `/data/train`; eval data lives ONLY
  in `/data/eval`. Never write a clip to both, never point a training script at
  `/data/eval`, never point the eval harness at `/data/train`. This physical
  split is the enforcement mechanism for the go/no-go gate's honesty — treat a
  clip that appears on both sides as a build-breaking bug, not a rounding error.
- Keep marginal per-user compute cost near zero: Stage 1 classifier head
  should run on-device; Stage 3 should be cheap API/library calls limited to
  segments, not the whole session.

## Commands

<!-- Fill in once the scaffold exists, e.g.: -->
<!-- `npm run test` — run test suite -->
<!-- `python ml/classifier/eval.py` — run the Stage 1 go/no-go eval -->
