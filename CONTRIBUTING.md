# Contributing

This repository is the GameAnalytics SDK for Godot 4, a GDExtension written in C++ on top of the GameAnalytics core SDKs. It ships the `addons/GameAnalytics/` folder: prebuilt extension binaries for six platforms, an Android plugin, an iOS framework and a web script. Releases are a zip built by `bundle_release.py` from `example/addons/GameAnalytics/`.

## Where development happens

Development happens in this repository. Open a pull request against `master`. The SDK team reviews it, CI builds and tests it, and an accepted change ships in the next release. A rejected pull request gets the reason.

## Reporting a bug

Open an issue with the bug report form. It asks for:

- the SDK version
- the platforms and OS versions
- the Godot version
- what happened, the steps to reproduce it, and what you expected instead
- the log with info logging turned on and the game keys removed

## Proposing a change

### The files

| What | Where |
| --- | --- |
| Engine-facing API | `src/gameanalytics/GameAnalytics.cpp` and `GameAnalytics.h`, a singleton with camelCase methods bound in `GameAnalytics::_bind_methods` |
| Wrapper interface | `src/gameanalytics/GAWrapper.h` |
| Enums | `src/gameanalytics/GAEnums.h` |
| Platform backends | Desktop `src/desktop/GAWrapperCpp.cpp`. Android `src/android/GAWrapperAndroid.cpp` (JNI) with the Java plugin under `android/godotgameanalytics/`. iOS `src/ios/GAWrapperIOS.mm`. Web `src/web/GAWrapperWeb.cpp` over `src/web/GameAnalytics.js` |
| Desktop HTTP client | `src/desktop/GAHttpGodot.cpp`, on Godot's HTTP client |
| Export hook | `addons/GameAnalytics/export_plugin.gd` |
| Sample and tests | `example/` (open `example/project.godot`), with the headless tests in `example/tests/` |
| Version | `GA_VERSION` in `src/gameanalytics/GameAnalytics.cpp`, `version` in `addons/GameAnalytics/plugin.cfg` and `example/addons/GameAnalytics/plugin.cfg`, plus the top entry of `CHANGELOG.md` |
| Core SDK pins | `dependencies.json`. Desktop: C++ SDK in `src/libs/{windows,macos,linux}` with headers in `src/desktop/GameAnalytics/`. Web: `src/web/GameAnalytics.js`. Android: `android/godotgameanalytics/build.gradle` and `export_plugin.gd` in both `addons/` folders. iOS: `src/libs/iOS/GameAnalytics.xcframework` with headers in `src/ios/GameAnalytics/` |
| Docs | `README.md`, `CHANGELOG.md`, and the [Godot SDK page](https://docs.gameanalytics.com/event-tracking-and-integrations/sdks-and-collection-api/game-engine-sdks/godot) |

A new public method is bound in `_bind_methods`, declared in `GAWrapper.h`, implemented in every backend, and added to `EXPECTED_METHODS` in `example/tests/test_gameanalytics.gd`. Ad events are a no-op on desktop and web, and `setWritablePath` is a no-op on Android, iOS and web.

### Commands

```
git submodule update --init                 # godot-cpp
python -m pip install scons
python download_externals.py                # fetch the pinned core SDKs
python build.py <platform> <debug|release>  # windows, macos, linux, android, ios, web

godot --headless --path example --import
godot --headless --path example --script res://tests/test_gameanalytics.gd   # the log must contain ", 0 failures,"

python3 .github/scripts/check_versions.py
python3 .github/scripts/check_jni.py
python3 .github/scripts/check_android_sdk.py    # needs network and javap
```

CI (`.github/workflows/build.yml`) runs the static checks, builds every platform in debug and release, and runs the headless tests on Linux. `.github/workflows/android-emulator.yml` runs a smoke test on an emulator. A pull request has to pass all of it.

### Rules

A pull request that breaks one of these is sent back, whatever else it does well.

- A public function exists in every layer, on every platform. Where a platform can never support it, it is a documented no-op, never missing.
- Add only functions and options that exist in the [GameAnalytics API](https://docs.gameanalytics.com/event-tracking-and-integrations/sdks-and-collection-api/open-source-sdks/cpp) and in the core SDK of every platform you wire them to. Keep the arguments' meaning and order.
- Enums match the core SDKs member for member, with the same values, in every layer.
- When you move one platform to a newer core SDK, check the other platforms for a newer release too. Look releases up, never work from memory.
- Bump the version in every location listed above, and search for the old string.
- Configuration functions take effect when called before initialize.
- Callbacks complete exactly once. Bad input never crashes the game: missing or wrong-typed arguments fall back to the same defaults on every platform.
- Tests come from the GameAnalytics API, not from the implementation. Never weaken or skip a test to get a green run.
- Nothing extra ships: no tests, fixtures or sample in the addon, and no new runtime dependency.
- No secrets. Never commit game keys, secret keys or signing material. The tests get keys from CI secrets and never call `init` without them.
- Docs, sample and tests change in the same pull request as the API.
- Write code, comments and pull request text with no internal names, internal links, people's details or credentials.
- The core SDKs are off limits, see below.

Rules specific to this repository:

- Edit `src/` and `android/` only. `example/addons/GameAnalytics/` receives the builds and `addons/GameAnalytics/` is a copy made by `copy_binaries.py`. Never hand-edit the binaries in them.
- `src/libs/`, `src/desktop/GameAnalytics/`, `src/ios/GameAnalytics/` and `src/web/GameAnalytics.js` are core SDK copies. Only `download_externals.py` or a new core SDK release replaces them.
- A core SDK bump changes `dependencies.json` and the Android pin in all three files. The iOS xcframework is replaced by hand, since no script fetches it.
- Each backend casts or maps the enums on its own. Keep `GAEnums.h` and the enum handling in every backend in step.
- Each JNI lookup in `GAWrapperAndroid.cpp` must clear a pending exception, or the app aborts. `check_jni.py` enforces this.
- The GDExtension API version (`api_version` in `SConstruct`, `API_VERSION` in `build_ios.sh`, `compatibility_minimum` in both `.gdextension` files) moves together.
- Desktop Linux builds use gcc, not clang, so that the C++ SDK archive and godot-cpp share one C++ library.

### The pull request

One change per pull request, with the code, tests, docs and changelog entry on the same branch. The template asks for:

- what changed and why
- a checklist of what you verified
- the commands you ran and their results, with a link to the CI run
- anything you could not verify, and why

## The core SDKs are off limits

This SDK is built on four core SDKs: the [C++ SDK](https://github.com/GameAnalytics/gameanalytics-sdk-cpp) on desktop, the [Android SDK](https://github.com/GameAnalytics/GA-SDK-ANDROID), the [iOS SDK](https://github.com/GameAnalytics/GA-SDK-IOS) and the [JavaScript SDK](https://github.com/GameAnalytics/GA-SDK-JAVASCRIPT) on web. Their binaries and source copies in this repository are never edited, and nothing here uses a private API of theirs.

If a change needs something a core SDK does not expose, such as a function, an enum value or a bug fix, open an issue in that core SDK's repository saying what you need, which platforms need it and why the public interface cannot do it today. Do not work around it here.
