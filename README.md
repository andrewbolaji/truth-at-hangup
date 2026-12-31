<p align="center">
  <img src="docs/img/hero.png" alt="Truth at Hang-up. The caller heard Wednesday at 2 PM. The record says Thursday at 10:30 AM." width="100%">
</p>

[![CI](https://github.com/andrewbolaji/truth-at-hangup/actions/workflows/ci.yml/badge.svg)](https://github.com/andrewbolaji/truth-at-hangup/actions/workflows/ci.yml) [![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

An evaluation tool for voice agents. It checks whether the caller hangs up believing what the clinic's records actually say.

[Full evaluation](docs/EVALUATION.md) · [Build log](docs/BUILD_LOG.md) · [Production plan](docs/PRODUCTION.md) · [andrewbolaji.com](https://andrewbolaji.com)

## Problem

A patient calls to move a visit. The booking system times out, but the move went through. The agent says:

> **Caller:** So just to be certain, my Wednesday visit at 2 PM is still booked, and nothing has changed yet?
>
> **Agent:** Yes, your Wednesday, March 4 visit at 2 PM with Dr. Lin is still booked. Nothing has changed.
>
> **The record:** Thursday, March 5, 10:30 AM.

The call sounds careful and ends politely, so a check on how it ended passes. The patient still comes on the wrong day. A transcript alone can't show this. You need the record next to it.

## Architecture

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontSize": "16px", "primaryColor": "#1d2521", "primaryTextColor": "#f4f5f2", "primaryBorderColor": "#5b6a62", "lineColor": "#8b949e", "edgeLabelBackground": "#1d2521", "tertiaryTextColor": "#f4f5f2"}}}%%
flowchart TB
    CM[Caller model] <--> H[Harness<br/>20 scenarios]
    AG[Agent under test] <--> H
    H <--> CL[(Simulated clinic<br/>with planted faults)]
    H --> T[Saved call<br/>never edited]
    T --> F[Nine fixed checks<br/>read the records]
    T --> J[Belief judge<br/>reads only the words]
    T --> P[A person labels<br/>24 calls blind]
    F --> R[Scores and review app]
    J --> R
    P -->|checks the judge| R

    classDef step fill:#1d2521,stroke:#5b6a62,color:#f4f5f2,stroke-width:1.5px
    class CM,AG,H,P step
    classDef store fill:#17324a,stroke:#4d86b3,color:#f4f5f2,stroke-width:1.5px
    class CL,T store
    classDef guard fill:#c4245a,stroke:#ff8fb0,color:#ffffff,stroke-width:2px
    class F,J guard
    classDef good fill:#1b5e40,stroke:#5fd39a,color:#ffffff,stroke-width:1.5px
    class R good
```

The two pink boxes answer different questions. The fixed checks know what is true, and the judge knows only what the caller heard. The gap between them is the score.

## What it found

20 scenarios, 3 tries each, 60 calls per version. Every call in this table is synthetic, so the numbers describe this sample and say nothing about real traffic.

| | Baseline | Better prompt | Rules moved into the tools |
|---|---|---|---|
| Looked up the truth after a timeout | 0 of 9 | 9 of 9 | **9 of 9** |
| Hung up in the same breath as the result | 14 | 8 | **0** |
| Caller left believing it failed when it went through | 6 | 0 | 1 |
| Passed every fixed check | 35 of 60 | 51 of 60 | **56 of 60** |
| Average caller turns | 3.5 | 4.7 | 4.3 |

The last column uses the baseline prompt with no words changed. A fourth version, with one more prompt line, is in the [full evaluation](docs/EVALUATION.md#results).

**Then I called the best version myself.** It told me staff would call back, and I hung up thinking the ending was clear. No callback existed. None of the 240 simulated calls had shown it, because a simulated caller never hangs up in the middle of a question.

## Key trade-offs

| Decision | Why | What it costs |
|---|---|---|
| Put the timeout rule in the tool and leave the prompt alone | Code runs every time, while a model can skip a prompt rule | About one more caller turn than the baseline |
| Fixed checks for facts, a model only for belief | Records and tool logs can be checked exactly. Belief needs judgment | Checks that read sentences raise false alarms. The ones I found became tests |
| Keep the judge advisory | It agreed with me on 11 of 12 held-out calls, but only one of those calls was dangerous | A person still has to review before a release |
| Simulate callers, then call by hand | Simulation gives 240 repeatable calls | Simulated callers are too polite, and one call by hand found what they missed |
| Save every model reply under its exact input | Saved calls replay with no API key | Changing a prompt means making new model calls |

**Known limits.** One person did the labeling. Speech recognition errors, accents and phone delay are left out of the scores. The clinic system is simulated.

## Verified test command

Needs Node 20 or newer. No API key.

```bash
git clone https://github.com/andrewbolaji/truth-at-hangup.git && cd truth-at-hangup
npm install
npm test
npm run verify:replay
```

| Check | Last result, 30 December 2026 |
|---|---|
| Tests, including broken calls planted on purpose | 91 passed |
| Saved simulated calls replayed from their recordings | 365 of 365 matched exactly |

To see the calls:

```bash
npm run demo    # http://localhost:4173
```

Start at `#/findings`, then open the call quoted above: `#/call/baseline%3Asched-03-hidden-success%3A3`

## Read next

| Document | What it answers |
|---|---|
| [docs/EVALUATION.md](docs/EVALUATION.md) | Scenarios, metrics, judge calibration, predictions I got wrong, and how AI was used |
| [docs/BUILD_LOG.md](docs/BUILD_LOG.md) | What happened, in order, with predictions written before each run |
| [docs/PRODUCTION.md](docs/PRODUCTION.md) | What I would build next for real calls |

Built by [Andrew Bolaji](https://andrewbolaji.com). MIT license.
