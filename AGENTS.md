# How To Build UI Automation

HarmonyOS smart watch codelab about instrumented UI tests with Test Kit. The app itself is a small target: a scrollable index with two buttons, a form page with five `TextInput` fields and a gesture page whose text changes after a two-finger pan. The point of the repo is `entry/src/ohosTest/ets/test/UITest.test.ets`, which starts the ability through `abilityDelegatorRegistry`, runs a shell command, finds components by id, hint and text, clicks, types, flings, injects a two-finger swipe with `PointerMatrix`, and saves screenshots with `driver.screenCap`. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` (app and `entry_test` module) |
| Language | ArkTS with ArkUI, Stage model, `Navigation` with `@Provide('pageStack')` |
| SDK | Target HarmonyOS 6.0.2(22), compatible 6.0.1(21) (`build-profile.json5`) |
| Kits | ArkUI; tests: Test Kit (`Driver`, `ON`, `PointerMatrix`, `UiDirection`, `abilityDelegatorRegistry`), Ability Kit |
| Permissions | None |
| Third-party packages | `@ohos/hypium` 1.0.28 (root `oh-package.json5`, `dependencies`) |
| Tested on | Huawei Watch 5, DevEco Studio simulator (README) |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/NavigationContainer.ets` | The `@Entry` page (only entry in `main_pages.json`); route names in `NavigationPaths`, replaces the stack with `Index` on start |
| `entry/src/main/ets/pages/Index.ets` | Buttons with ids `Form` and `Gesture`, a trailing `End` text reached by scrolling |
| `entry/src/main/ets/pages/FormPage.ets` | `List` of `TextInput`s; each input's id and placeholder are the field name (`Name`, `Surname`, `Mail`, `Password`, `Phone`) |
| `entry/src/main/ets/pages/GesturePage.ets` | Text with id `GestureText`; `PanGesture({ fingers: 2 })` sets it to `Gesture Triggered` |
| `entry/src/ohosTest/ets/test/UITest.test.ets` | Test suite: `navigationTest`, `gestureTest`, `focusTest`, `scrollTest` |
| `entry/src/ohosTest/ets/test/List.test.ets` | Registers the suite |

## How the tests find things

- Tests depend on component ids (`Form`, `Gesture`, `GestureText`), placeholders (`ON.hint('Name')`) and literal texts (`End`, `Gesture Triggered`). Renaming any of them in the pages breaks the tests; change both sides together.
- Screenshots go to the app context's `filesDir` (`home.png`, `form.png`, `gesture_def.png`, `gesture_trig.png`, `focused.png`); pull them with `hdc file recv`.
- Tests navigate back with `driver.pressBack()` after each case and expect to start from the index page.

## Build and run

1. Open the repository root in DevEco Studio 6.0.2 or later; the first sync runs `ohpm install` (pulls `@ohos/hypium`).
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build the app: `hvigorw assembleHap --mode module -p product=default`.
4. Run the tests: right-click `entry/src/ohosTest` > Run 'Tests in ohosTest' on a connected watch or the wearable emulator. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first. README titles use "How To ..." with every word capitalized.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
