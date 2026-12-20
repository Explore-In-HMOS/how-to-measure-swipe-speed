# How To Measure Swipe Speed

HarmonyOS smart watch codelab: a swipe pad measures each swipe with a `PanGesture` (distance between the start and end offsets divided by the elapsed `Date.now()` time), names the dominant direction (left, right, up, down), shows the speed on a `Progress` ring gauge (full at 4000 per second) colored green, yellow or red (below 800, below 2000, above), and keeps average, maximum and count with a mini bar chart of the last 10 swipes and a reset button. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, single page in a `Scroll` |
| SDK | HarmonyOS 5.1.0(18), target and compatible (`build-profile.json5`); hvigor model 6.0.0 |
| Kits | ArkUI only for the sample logic |
| Permissions | None |
| Tested on | Huawei Watch 5 |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | Whole sample: `SwipeRecord`, `calculateSpeed`, `updateStats`, color thresholds (`getSpeedColor`, `getBarColor`), gauge (`getGaugeProgress`), swipe pad with `PanGesture({ direction: PanDirection.All })` |

## How the speed is measured

- `onActionStart` stores the offset and time, `onActionEnd` computes `distance / elapsed`. Swipes shorter than 5 units or 5 ms are dropped.
- `GestureEvent.offsetX`/`offsetY` are in vp, so the speed is vp/s (the UI and README say px/s). Convert with `vp2px` if pixel speed is needed.
- The pan starts only after the default 5 vp threshold, so the first part of the motion is not timed. `event.velocity` is an alternative source for the end speed.
- The slow/medium/fast thresholds are duplicated in `updateStats` and `getBarColor`; change both together.

## Build and run

1. Open the repository root in DevEco Studio 5.1 or later; the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on a watch or the emulator. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first. README titles use "How To ..." with every word capitalized.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
