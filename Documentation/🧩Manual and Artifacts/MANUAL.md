# Noise Gate & Expander — user manual

## Purpose
It is a downward expander with a hold time on each channel. It reduces noise between notes. There is one unit for each pad.

This repository holds the tile and a notice page. The effect itself is in AUDIO.Sampler.

## Before you start
- Use a browser with Web Audio.
- Use the APK.audio portal. The page takes its colors from the portal.
- Lower your monitor level before you change an effect.

## Install and start
You install nothing for this tile. The Launch Pad reads `display.json` and shows the tile.

There are three ways to open the effect:
- Click the tile. It opens the desk window (route `#/gate`).
- Click the desktop icon `Noise Gate & Expander`. It opens the faceplate alone.
- Open `APK:Softapps/AUDIO/AUDIO.Sampler/index.html#/gate` for the whole Sampler with the faceplate.

## How to operate
CAUTION: A large level or gain value can make loud sound. Start at a low monitor level.

1. Open the tile `Noise Gate & Expander` on the Launch Pad.
2. Set `THRESHOLD` above the noise level.
3. Set `RANGE` to the depth of reduction.
4. Set `ATTACK` short for drum hits.
5. Set `HOLD` and `RELEASE` to keep the tail.
6. Raise `HYSTERESIS` if the gate chatters.

## The screen
The faceplate, from the Mixer page (`OS/Mixer/index.html?fx=gate`):

![Noise Gate & Expander faceplate drawn by the Sampler](../%F0%9F%93%B8Shots/AUDIO.PROCESS.Gate-faceplate.png)

- A graph shows input against output. The dashed line is unity.
- A lamp shows `OPEN`.
- Sliders: `THRESHOLD`, `RANGE`, `RATIO`, `KNEE`, `HYSTERESIS`, `ATTACK`, `HOLD`, `RELEASE`.

The notice page of this repository, which a browser shows if you open the folder:

![Notice page of AUDIO.PROCESS.Gate](../%F0%9F%93%B8Shots/AUDIO.PROCESS.Gate-pointer-page.png)

The notice page has a link to the Sampler and a `?` button. Press `F1` to read the inputs, outputs and controls.

## Troubleshooting
| Problem | Cause | Action |
|---|---|---|
| The gate opens and closes quickly | The signal sits on the threshold | Raise `HYSTERESIS` or `HOLD` |
| The start of a hit is lost | `ATTACK` is long or `THRESHOLD` is high | Lower both |
| The notice page has no colors | You opened the file from disk | Open it through the portal |
| The tile opens a notice and not the effect | The `route` key is missing or wrong | Set `route` to `#/gate` in `display.json` |

## Limits
- This repository has no audio engine. It cannot process sound alone.
- The effect settings stay in the browser. Another browser does not see them.
