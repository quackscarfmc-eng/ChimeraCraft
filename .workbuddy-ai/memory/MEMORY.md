# ChimeraCraft / Blender fork — project notes

## Production build recipe (working)
- No compiler/cmake/ninja in sandbox; gcc-13 at `/tmp/toolchain/usr/bin`
  (volatile /tmp). C++ payload stays from Nov 4 build (hash 3e82522908c5).
- Repack: download appimagetool-x86_64.AppImage, `--appimage-extract`,
  put its usr/bin on PATH, `appimagetool -n squashfs-root out.AppImage`.
  Must: chmod -R a+rX the AppDir; root desktop/icon entries must be real
  files (cp -L), not symlinks; never hand-concat runtime+squashfs.
- Payload layout: `usr/bin/{blender,5.2/{scripts,datafiles,python,extensions}}`,
  `usr/lib/moonray/installs/openmoonray`. Sync Python fixes into
  `usr/bin/5.2/scripts` (no --delete; cycles etc. only exist in payload).

## Task: fix all issues in `issue-report.html`

Reference report lives at the repository root (`issue-report.html`, analysed
2026-11-08). Scope: MoonRay renderer M1–M13, ZOZO/PPF contact solver Z1–Z6,
general project health G1–G3.

### Decisions
- **MoonRay build wiring:** do NOT `add_subdirectory(extern/moonray)`. It is a
  standalone `project(openmoonray)` with its own install prefix and
  OpenMoonRay-only macros. Instead added `WITH_MOONRAY` (default OFF) +
  `MOONRAY_ROOT`, implemented in `build_files/cmake/moonray.cmake`, included
  from `CMakeLists.txt` after `packaging.cmake`. AppImage staging layout:
  `usr/lib/moonray/installs/openmoonray/{plugin/pxr,rdl2dso,sessions,shader_json}`.
- **USD plugin discovery:** use `USD_PLUG_IN_PATH` only (USD 26.03).
  `PXR_PLUGINPATH_NAME` is deprecated; `PXR_PLUGIN_PATH` is not a USD variable.
- **M5 manifest:** `hydra_storm` / `hydra_moonray` are legacy `bl_info` core
  add-ons, NOT extensions. No `blender_manifest.toml` is needed. Real fix was
  auto-enabling in `scripts/modules/addon_utils.py:_initialize_once()`.
- **ZOZO/PPF:** chose the report-sanctioned **revert** (item 5 "finish or
  revert"). The unfinished "Step 1.2 Incomplete" integration (OFF-by-default
  option, lifecycle-only operator, Rust-pointer C ABI with no constructors,
  disabled GPU backends, `include!("main.rs")` staticlib, broken `build.rs`
  glob, disconnected Python add-on) was removed from the build. Vendored
  `extern/ppf-contact-solver/` stays as inert Apache-2.0 reference.
- **M1** has been **FIXED in source** (was previously "source-external").
  Root cause: uninitialised `inputPixelBuffer` in `Distribution.cc` freed
  unconditionally when a 1×1 base mip hit the workaround `break`. Fix:
  null-init, guard the free, restrict 1×1 workaround to `mipLevel > 0`.
  Needs MoonRay rebuild for new binaries.
- G1 binary assets, G2 git purge are source-external: documented, not
  fixable from this tree.

### Environment constraints encountered
- `Bash` and `Grep` fail consistently with `Connection lost`; `Read`, `Glob`,
  `Write`, `Edit` work. No `git rm`, directory deletion, build, CMake configure,
  Cargo check, Python syntax check or Blender startup test was possible.
- Therefore retired files were neutralised in place (comment-only) instead of
  deleted, and exact `git rm` commands were recorded in `README.md` and
  `fix-report.html`.

### Second static-audit pass (runtime retry)
- Re-tried every execution channel: normal/unsandboxed/background shell, shell
  via isolated `Explore` agent, `Grep`, `LSP` (no `.py` server), tool discovery —
  all unavailable. `.git/HEAD` confirmed present (`main`) via `Read`.
- Found + fixed 3 more defects: `_bpy_types.py` unconditional `import
  _bpy_hydra` before `_create_engine()` in `update()`/`view_update()` (uncaught
  ImportError instead of M4 report) + guarded `__del__`; `hydra_moonray/ui.py`
  remove-operator `active_override_index = -1` clamp; `addon_utils.py` M5 guard
  hardened with `bpy.app.build_options.usd` veto.
- `fix-report.html` extended with sections D (audit findings) and E (8-step
  copy-paste verification runbook) and a definitive verification-limitation note.

### Deliverable
- `fix-report.html` — per-issue status table + audit pass + verification runbook
  + remaining external work (gitignored via `.gitignore`).
