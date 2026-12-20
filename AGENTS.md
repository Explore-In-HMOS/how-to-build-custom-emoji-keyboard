# How To Build Custom Emoji Keyboard

HarmonyOS smart watch codelab that replaces the system keyboard of a `TextInput` with an emoji-only panel through the `customKeyboard` attribute. The emoji set is generated at runtime from six Unicode code point ranges with `\p{Emoji}` regular expressions, shown as a category bar plus a three-row, horizontally scrolling grid; tapping an emoji appends it to the input, "D" closes the panel, and a button opens it with `focusControl.requestFocus`. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, single page |
| SDK | HarmonyOS 6.0.1(21), target and compatible (`build-profile.json5`) |
| Kits | ArkUI only for the sample logic (`TextInput`, `TextInputController`, `customKeyboard`, `Grid`, `List`, `focusControl`) |
| Permissions | None |
| Bundle name | `com.hmosdemos.wearable.how_to_build_custom_emoji_keyboard` |
| Tested on | Huawei Watch Kids Watch, Watch 5, Ultimate 2 (per README) |
| Tests | Template Hypium tests only (`entry/src/test/`, `entry/src/ohosTest/`) |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | `SmartWatchEmojiKeyboard`: `TextInput` with id `emojiInput`, the `CustomEmojiKeyboard` builder, "Open Emoji Keyboard" button |
| `entry/src/main/ets/model/UnicodeEmoji.ets` | `UNICODE_RANGES` (Smileys, Symbols, Transport, Supplem, Extended, Dingbats), filtering, `CATEGORIZED_EMOJIS` built once at module load |

## How the emoji set is built

- Each code point in a range is kept if it matches `\p{Emoji_Presentation}`; if it only matches `\p{Emoji}`, U+FE0F (VS16) is appended to force emoji style; `\p{Emoji_Component}` characters are skipped.
- The category icon is the first emoji of the category, so a range that filters down to nothing would break the bar (`cat.emojis[0]`).
- Generation runs over about 1,200 code points at startup; keep new ranges small or cache the result.
- The panel closes with `TextInputController.stopEditing()`; the input keeps focus handling through its `id`.

## Build and run

1. Open the repository root in DevEco Studio 6.0.1 or later; the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on a watch or the emulator. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first. README titles use "How To ..." with every word capitalized.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
