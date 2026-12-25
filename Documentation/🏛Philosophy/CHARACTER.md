# Character — AUDIO.PROCESS.Gate

## What it cares about
It cares that the effect exists once. The page here tells the truth about where the effect runs.

## Its voice
The page speaks plainly:

> A launcher pointer. This entry has no interface or engine of its own.
> — `index.html:31`

The engine that it points at (in AUDIO.Sampler) speaks like this. Each line is one line of a longer comment.

> A GATE COMES UP SHUT. The attenuation cannot be initialised in here
> — `AUDIO.Sampler/libControl/Effects/Gate/oaGate.js:296`

> once. A gate that came up open would pass a block of whatever the channel
> — `AUDIO.Sampler/libControl/Effects/Gate/oaGate.js:299`

> Every OPEN -> CLOSED edge this processor has ever made. Chatter is a
> — `AUDIO.Sampler/libControl/Effects/Gate/oaGate.js:307`

Each engine file also says that its looks are a homage to classic hardware, with no affiliation or endorsement.

## Odd choices
- The gate starts shut. A counter records every close edge and is never reset, so that a test cannot be fooled.
- The page says the window is `Noise Gate`. The desktop display is named `Noise Gate & Expander`.
- A notice page still describes its inputs and outputs, so `F1` answers even here.

## Scars
- Copies of the engine once sat in `src/`. They were removed, because a copy that nothing loads drifts and reads as live to a search.
- The desktop tile once opened this stub page, which loads no audio code. The tile then showed no application (PLAN-3315.01, `PODS/POD.THIN/OS/Launch Pad/app-database/build-app-database.js`).
