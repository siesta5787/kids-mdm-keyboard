# Kids MDM Keyboard — notes for Claude Code

## What this is

The on-screen keyboard (IME) for the kid's phone in the Kids MDM stack, package
`com.kidsmdm.keyboard`. Exists because stock keyboards (Gboard etc.) offer GIFs/stickers,
network features and routes into Settings. Built on **Fossify Keyboard**, copied as plain files
(not a GitHub fork) from `FossifyOrg/Keyboard` at commit
`3594dae58c289ff71456b7e38fbb45f94fba16e6` (2026-12-14, upstream v1.9.1), GPL-3.0. The first
commit in this repo is that unmodified copy (minus upstream's `.github/`), so
`git diff <first commit>` shows every Kids MDM change.

Public since 2026-12-15 (kid-phone-server can only fetch GitHub releases from public repos).
Phones get it by the parent adding `siesta5787/kids-mdm-keyboard` to the server's app catalog and
ticking it for a phone; kids-launcher-mdm v0.61.0+ (`KeyboardPolicy`) then makes it the only
keyboard.

## Kids MDM changes (keep these when pulling upstream changes)

- **Only the IME service ships.** Deleted: `activities/` (Main, Splash, Settings,
  ManageClipboardItems, SimpleActivity), `dialogs/` (incl. `SwitchLanguageDialog`, which linked
  to settings), the activity adapters, their layouts and menus, the 38 launcher-icon aliases.
  The manifest also `tools:node="remove"`s the screens and the exported
  `FossifyBroadcastReceiver` that Fossify Commons merges in, plus its `queries` and
  `WRITE_GLOBAL_SETTINGS`. `allowBackup=false`. Check the merged manifest after any upstream or
  Commons update: `aapt2 dump xmltree --file AndroidManifest.xml <apk>`.
- **`res/xml/method.xml`** has no `android:settingsActivity`, so Android's keyboard settings show
  no settings entry for it.
- **No settings UI, fixed config** (`helpers/Config.kt`): upstream defaults except
  `vibrateOnKeypress`, `showPopupOnKeypress`, `showEmojiKey` default to false. Prefs code is
  left as upstream so nothing else changes; nothing can write them.
- **Top bar**: the settings gear (`settings_cog`) is now `emoji_palette_open` (opens the emoji
  palette). The clipboard panel's "manage" button is gone (it opened the deleted activity).
  Clips can still be pinned/unpinned inside the panel.
- **Comma key**: every `res/xml/keys_*.xml` had the comma as a `keyRole="tools"` key with a
  long-press popup (`popup_tools*.xml`: emoji + settings) and an emoji hint icon. Those
  attributes and the popup XMLs are removed, as are `KEYCODE_POPUP_EMOJI`/`KEYCODE_POPUP_SETTINGS`
  and the tools-key code in `SimpleKeyboardIME.constructKeyboard`.
- **Space bar long press** does nothing (upstream opened `SwitchLanguageDialog`), and **sliding on
  the space bar no longer moves the cursor** (v0.1.1, at the user's request - too easy to trigger
  by mistake): `MyKeyboardView`'s ACTION_DOWN sets `mLastSpaceMoveX = 0` instead of `-1`, so the
  ACTION_MOVE cursor branch never runs.
  `onEmojiOrLanguageLongPressed` only opens the emoji palette.
- Kotlin/resource namespace stays `org.fossify.keyboard` (no mass rename); only `APP_ID` in
  `gradle.properties` is ours. The `foss`/`gplay` flavors are removed (Commons supplies
  `is_google_play_build=false`).

Not changed and still present: the voice-input button (switches to another installed voice
IME; harmless once the launcher limits permitted input methods), the clipboard bar and panel,
emoji palette, number-row/long-press accent popups.

## Build / release

- Local: `ANDROID_HOME=~/Android/Sdk ./gradlew assembleDebug assembleRelease` (JDK 17+). Per the
  stack-wide rule, don't install local builds on a kid's phone.
- CI `build.yml`: unsigned build on PRs and `main` pushes, APKs as artifacts.
- CI `release.yml`: push tag `vX.Y.Z` matching `VERSION_NAME` in `gradle.properties` (bump
  `VERSION_CODE` too). Signs with the shared Kids MDM release key from repo secrets
  `RELEASE_KEYSTORE` (base64 PKCS12), `RELEASE_KEYSTORE_PASSWORD`, `RELEASE_KEY_ALIAS` (same names
  as kids-launcher-mdm and kids-mdm-browser), checks the certificate SHA-256, then publishes
  `kids-mdm-keyboard.apk` as the release asset. Secrets were set 2026-12-15 from
  `~/.android-keys/kids-mdm-server/` (its `set-secrets.sh` re-uploads the key to all four repos;
  `../set-repo-secrets.sh` outside this repo does just this one, prompting for the password).

## Launcher integration (kids-launcher-mdm v0.61.0, PR #22)

The launcher's `server/KeyboardPolicy.kt` does the locking down whenever this app is installed
and usable: `setPermittedInputMethods(listOf("com.kidsmdm.keyboard"))`, sets it as the default
keyboard (`setSecureSetting(DEFAULT_INPUT_METHOD, ...)`), and switches straight back if anything
else becomes the default (system keyboards can't be blocked by the permitted list). The input
method id is `com.kidsmdm.keyboard/org.fossify.keyboard.services.SimpleKeyboardIME` - renaming
the service class changes it (the launcher looks it up by package, so that's fine, but anything
hardcoding the id would break). See the launcher's CLAUDE.md for the details.
