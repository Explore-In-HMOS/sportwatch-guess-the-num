# Guess The Num

One-page number guessing game for SportWatch. Each round shows three different numbers from 1 to 9 on buttons; one of them is the secret number. One tap reveals it and shows whether the guess was right, then "Play Again" starts a new round. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | SportWatch, `deviceType: ["liteWearable"]` in `entry/src/main/config.json` |
| Language | JavaScript with HML and CSS (lite JS framework, `apiType: "faMode"`). Not ArkTS: there is no `.ets` code and no `module.json5` |
| SDK | compatible 5.1.0(18), target 5.1.1(19) (`build-profile.json5`) |
| System modules | None imported |
| Permissions | None |
| Tested on | Huawei SportWatch devices (README, no models named) |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/config.json` | Bundle name, device type, ability, page list, permissions |
| `entry/src/main/js/MainAbility/pages/index/index.js` | Game state and rules (`startGame`, `guessNumber`) |
| `entry/src/main/js/MainAbility/pages/index/index.hml`, `index.css` | Layout and style, fixed 454 x 454 px container |

## How a round works

- `startGame()` draws the three buttons, picks `secretNumber` from them and resets `gameOver` and `hasGuessed`.
- `startGame()` refuses to start while `hasGuessed` is false and a secret number exists, so a round cannot be skipped.
- `guessNumber(num)` allows one guess per round: it sets `gameOver`, and further taps are ignored until "Play Again".

## Build and run

1. Open the repository root in DevEco Studio 5.1.1 or later (`modelVersion` in `hvigor/hvigor-config.json5`) and let it sync.
2. The Previewer or the SportWatch emulator is enough; the game uses no sensors or network.
3. `signingConfigs` in `build-profile.json5` is empty. Configure signing locally before installing on a watch: [Run on a SportWatch](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#6-run-on-a-sportwatch).
4. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools. The repo has no automated tests.

## Conventions

- Lite JS only: `@system.*` modules, no `@kit.*` or `@ohos.*` imports, no ArkUI components.
- Game texts are hard-coded in `index.js` and `index.hml`; the `i18n` files only hold template strings.
- Write "SportWatch" in this repo. Keep `liteWearable` in `config.json` and the bundle name as they are: they are identifiers.
- Write "HarmonyOS" with no suffix or other spelling.
- The first line of `README.md` is the catalog index note; keep it first.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
