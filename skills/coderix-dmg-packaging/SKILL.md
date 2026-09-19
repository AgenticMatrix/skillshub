---
name: coderix-dmg-packaging
title: 桌面应用打包
title_en: DMG Packaging
category: 软件研发与 IT
category_en: Software & IT
tags:
  - DevOps
  - CI/CD
  - 打包
description: >
  Package the Coderix Electron desktop app into a macOS .dmg installer. Use when
  the user wants to build/release Coderix as a distributable DMG (unsigned universal
  x64+arm64), with anti-reverse-engineering (bytenode V8 bytecode + renderer
  obfuscation), a bundled Bun-compiled `coderix` CLI, and first-launch auto-install
  of the CLI + `~/.coderix` config. Covers the one-command build, the pipeline,
  and the hard-won gotchas (single-instance lock, pnpm staging, universal merge,
  Bun $bunfs paths, fresh-install config bootstrap).
---

# Coderix DMG Packaging

## Overview

This skill packages `packages/coderix-desktop` into a single distributable
`Coderix-<version>-universal.dmg`. The result is a **universal (x86_64 + arm64),
unsigned** Electron app that:

1. is **hard to reverse-engineer** — main process compiled to V8 bytecode (bytenode),
   renderer JS obfuscated (javascript-obfuscator);
2. **ships a Bun-compiled `coderix` CLI** (native Mach-O, no Node.js needed);
3. on **first launch** auto-installs the `coderix` command onto PATH and bootstraps
   `~/.coderix/{settings.json,skills,sessions,scratchpad}` — equivalent to running
   the repo's `./install.sh`.

## One-command build

```bash
bash packages/coderix-desktop/scripts/build-dmg.sh
```

Output: `packages/coderix-desktop/release/Coderix-0.1.0-universal.dmg` (~227 MB).

## Prerequisites

- `node` (>= 22) and `pnpm` (monorepo), `bun` (CLI compile — auto-detected at
  `command -v bun` or `~/.bun/bin/bun`)
- macOS-only tools: `sips`, `iconutil` (both ship with macOS)
- `python3` + Pillow only if regenerating the icon from scratch (fallback path)
- `bytenode`, `javascript-obfuscator` in the desktop package's dependencies
- `ELECTRON_MIRROR=https://npmmirror.com/mirrors/electron/` is set inside the script
  for China-network downloads

## Pipeline (what `build-dmg.sh` runs)

1. **Preflight** — verify node/pnpm/bun/sips/iconutil/electron-vite/electron-builder/
   bytenode/javascript-obfuscator/electron binary.
2. **electron-vite build** → `dist/main`, `dist/renderer`, `dist/preload`.
3. **Main-process bytecode** — `scripts/compile-bytecode.mjs` compiles
   `dist/main/**/*.cjs` → `.jsc` (bytenode, `electronMain: true`) and writes a loader
   `index.cjs` that patches `Module._resolveFilename` to redirect `.cjs` → `.jsc`.
4. **Renderer obfuscation** — `scripts/obfuscate-renderer.mjs` runs
   javascript-obfuscator over `dist/renderer/assets/*.js` (conservative, React-safe).
5. **Icon** — `assets/icon.png` (purple lightning bolt) → iconset → `assets/icon.icns`
   via `sips` + `iconutil`; `scripts/gen-icon.py` regenerates the PNG if missing.
6. **CLI compile** — `bun build --compile --minify` on
   `packages/coderix-cli/src/cli/main.tsx` → `.build-dmg/cli/coderix-{arm64,x64}`.
7. **Staging** — assemble a self-contained dir (see gotcha #2) with dist/assets/
   electron-builder.yml, the CLI binaries, bundled `skills/` + `default_settings.json`,
   and a trimmed package.json.
8. **electron-builder** — `--mac dmg --universal`, unsigned
   (`CSC_IDENTITY_AUTO_DISCOVERY=false`), `asar` on.

## Files map

| Path | Role |
| --- | --- |
| `packages/coderix-desktop/scripts/build-dmg.sh` | orchestrator |
| `packages/coderix-desktop/scripts/compile-bytecode.mjs` | main-process → V8 bytecode + loader |
| `packages/coderix-desktop/scripts/obfuscate-renderer.mjs` | renderer obfuscation |
| `packages/coderix-desktop/scripts/gen-icon.py` | purple lightning-bolt icon (Pillow) |
| `packages/coderix-desktop/electron-builder.yml` | `extraResources`, `x64ArchFiles`, targets |
| `packages/coderix-desktop/src/main/cli-installer.ts` | `installCli` / `uninstallCli` / `bootstrapConfig` / `getCliStatus` |
| `packages/coderix-desktop/src/main/index.ts` | `bootstrapConfig()` before `loadConfig()`; `autoInstallCli()` |
| `packages/coderix-desktop/src/main/tray-manager.ts` | "CLI" submenu (install/uninstall) |
| `packages/coderix-cli/src/cli/main.tsx` | `--version` fallback for compiled binary |
| `config/default_settings.json`, `resources/skills/` | shipped into the bundle for first-launch bootstrap |

## Gotchas (hard-won — do not regress)

1. **Single-instance lock collision.** The staging `package.json` MUST set
   `productName: "Coderix"`; otherwise `app.getName()` falls back to `@coderix/desktop`
   and `userData` collides with a running `pnpm dev` instance, so the packaged app
   quits immediately with exit 0.
2. **pnpm workspace symlinks.** electron-builder only collects `node_modules` listed in
   the (staged) `package.json` `dependencies`. Materialize `bytenode`, `node-pty`, and
   `node-addon-api` into staging with `cp -RL`, and trim the staged `package.json` to
   only those runtime-external deps (the rest are already bundled into `dist/main`).
3. **Universal merge vs. identical Mach-O.** The Bun CLI binaries are byte-identical in
   both arch builds; `@electron/universal` throws "same in both … not covered by
   x64ArchFiles". Fix: `mac.x64ArchFiles: '**/cli/**'` in `electron-builder.yml`.
4. **Don't lipo the Bun binaries.** `lipo -create` on two ~70 MB Bun executables gets
   OOM-killed (exit 137). Ship two single-arch files and select by `process.arch` at
   install time instead.
5. **Bun `$bunfs` paths.** In a `bun build --compile` binary, `import.meta.url` resolves
   to `file:///$bunfs/...`, so the CLI cannot `readFileSync` its own `package.json`
   (`--version` needs a fallback) nor reach `resources/skills`/`default_settings.json`.
   Do the config bootstrap from the Electron app, not the CLI binary.
6. **Fresh-install quit bug.** `bootstrap()` calls `loadConfig()` first; on a machine
   with no `~/.coderix/settings.json` it throws "No model configured" and `app.quit()`.
   Call `bootstrapConfig()` BEFORE `loadConfig()` so a fresh install opens a window.
7. **CLI install dirs** (priority): `/opt/homebrew/bin` → `/usr/local/bin` →
   `~/.coderix/bin` (last resort appends PATH to shell rc). Never overwrite a real
   (non-symlink) file; only re-point symlinks that point into a `Coderix.app`.
8. **node-pty** ships N-API prebuilds (ABI-stable) — `npmRebuild: false`, and
   `asarUnpack: ['**/*.node', '**/spawn-helper']`.

## Verification

```bash
# produced artifact
ls -lh packages/coderix-desktop/release/Coderix-0.1.0-universal.dmg

# main process is bytecode (no readable .cjs, only .jsc + loader)
npx asar list release/mac-universal/Coderix.app/Contents/Resources/app.asar | grep 'dist/main'

# bundled CLI + resources are outside the asar
ls Coderix.app/Contents/Resources/cli/           # coderix-arm64, coderix-x64
ls Coderix.app/Contents/Resources/skills/        # web-bridge/
ls Coderix.app/Contents/Resources/config/        # default_settings.json
```

End-to-end fresh-install smoke test (clean HOME):

```bash
APP=.build-dmg/staging/release/mac-universal/Coderix.app
TESTHOME=$(mktemp -d)
HOME="$TESTHOME" "$APP/Contents/MacOS/Coderix" >/tmp/log 2>&1 &
sleep 12
# expect: "Bootstrap complete", "Config loaded:", "CLI installed:"
# expect: $TESTHOME/.coderix/{settings.json,skills/web-bridge, sessions,scratchpad}
# expect: /opt/homebrew/bin/coderix symlink → …/Resources/cli/coderix-<arch>
# then:  coderix --version   →  "coderix 0.1.0 / darwin <arch> / shell zsh"
# cleanup: pkill -f 'Coderix.app/Contents/MacOS/Coderix'; rm -f /opt/homebrew/bin/coderix; rm -rf "$TESTHOME"
```

## Icon / logo (generation & sizing)

The app icon is a purple lightning bolt on a near-black → deep-purple gradient.
`build-dmg.sh` (step 5) generates it automatically **only when `assets/icon.png`
is missing** — via `python3 scripts/gen-icon.py` (needs Pillow) — then bakes it into
`assets/icon.icns` with `sips` + `iconutil`. So a fresh checkout with no icon asset
still builds; supply your own `assets/icon.png` to override.

```bash
python3 packages/coderix-desktop/scripts/gen-icon.py   # regenerate assets/icon.png by hand
```

### Design

- **Background is a rounded-square tile** sized to ~83% (`tile = 850`, i.e. 850×850)
  centered on the 1024 canvas with a small transparent margin (`margin = 87`), corner
  `radius = 187` (≈22% of the tile). Adjust `tile` to change the tile size
  (`margin = (1024 − tile) / 2`, `radius ≈ 0.22 × tile`).
- **The glyph (bolt) is the "logo size" knob.** Bolt height = `98 × scale` px; we keep
  it ≈ 64% of the canvas (≈ 77% of the 850 tile).

### Sizing knobs in `gen-icon.py`

| Variable | Meaning | Current |
| --- | --- | --- |
| `tile`   | background tile size (centered, transparent margin around) | `850` |
| `radius` | background corner radius (≈0.22 × tile) | `187` |
| `scale`  | bolt size — bolt height = `98 × scale` px | `6.664` → 653px ≈ 64% |
| `tx`,`ty`| bolt top-left offset (keeps it centered) | `232`, `186` |

To resize the bolt, change `scale`, then re-center:
`tx = 512 − 42·scale`, `ty = 512 − 49·scale` (42 / 49 are the bolt's x/y centers in the
100×100 `bolt100` box). E.g. `scale = 8.33` ≈ 80% height (too big); `scale = 6.8` ≈ 65%.
To resize the tile, change `tile` and recompute `margin`/`radius` as above.

Recolor via `BG_TOP` / `BG_BOT` (background gradient) and `bolt_tex` / `glow`
(bolt body + halo). After any edit, re-run `gen-icon.py` + the iconset→icns step (or
just re-run `build-dmg.sh`), then rebuild the DMG.

## Notes / scope

- Unsigned by design. **Locally built + mounted**, the DMG carries no quarantine, so
  first open shows the mild Gatekeeper "unidentified developer" (right-click → Open to
  run). But **transferred via WeChat / downloaded**, macOS adds a `com.apple.quarantine`
  xattr to the DMG (and the dragged-out `.app` inherits it), which upgrades Gatekeeper
  to the harsher "Apple cannot verify … malware" hard block. Recipient-side fix: remove
  the marker (`xattr -dr com.apple.quarantine "/Applications/Coderix.app"`, or on the
  DMG before mounting), or right-click → Open / System Settings → Privacy & Security →
  "Open Anyway". Permanent fix: sign + notarize with a Developer ID (`APPLE_TEAM_ID`).
- The DMG grew ~130 MB from the two Bun CLI binaries; if size matters, ship a single
  host-arch CLI instead of both.
- Re-run the whole script after any source change; it is idempotent but rebuilds from
  scratch (electron-vite → bytecode → obfuscation → bun compile → electron-builder).
