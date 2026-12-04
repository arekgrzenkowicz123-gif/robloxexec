# robloxexec

Script executor payload for Roblox mobile. Builds on GitHub Actions — no local setup.

## How it works
A native library (`.so` / `.dylib`) is injected into the Roblox app package.
It hooks `luaD_throw` to capture the game's `lua_State`, then executes Luau
scripts written in the overlay editor.

## Build
1. Push to this repo (or Actions → build → Run workflow).
2. Download the artifact from the finished run:
   - `android-payload` → `libexec_hook.so`
   - `ios-payload` → `RobloxExec.dylib`

## Install (Android, no root)
1. MT Manager → Roblox APK → View → `lib/arm64-v8a/` → add `libexec_hook.so`.
2. `classes.dex` → `com/roblox/client/ActivityNativeMain` → `onCreate` → add:
   const-string v0, "exec_hook"
   invoke-static {v0}, Ljava/lang/System;->loadLibrary(Ljava/lang/String;)V
3. Sign → install.

## Install (iOS)
Sign the dylib-injected IPA with ESign / Scarlet / Sideloadly / TrollStore.

## Offsets
`exec_hook.cpp` requires per-version offsets for `luaD_throw` and `luau_load`
(see `tools/offsets.md`). Update them whenever Roblox updates.

## Status
- [x] Build pipeline
- [ ] Offset finder (planned)
- [ ] Working execution on current Roblox version
