# ZANTA-BUILD.md — Zanta Remote 1.0.0 (proof build)

- Base tag: 1.5.3, commit 95cca3f661f635b3cc85c04935fe8d96d8f432ef
- hbb_common submodule: pinned commit fae47e024dd83cef6aaecde0aa7d11731df11649;
  branding committed on branch zanta/v1.0.0 of the fork zant0132/hbb_common
  (APP_NAME, RENDEZVOUS_SERVERS, RS_PUB_KEY). Main fork submodule pointer
  updated to that commit.
- Server hostname (TEMP pilot): remote.zantasoft.com
- Server public-key fingerprint (sha256): 027f4605...a20eb11d
- Key itself: NEVER stored here. The private key stays on the server only.
  This is a TEST key — the client must be rebuilt with the production VPS
  key before any pilot.
- Branding applied by: build-kit/apply-branding.py, plus hand fixes:
  APP_NAME was NOT changed by the script (its c_edits list was never
  applied) and was fixed by hand; Cargo [package] name was reverted to
  "rustdesk" because build.py and the Windows workflow hardcode
  target/release/rustdesk.exe; LegalCopyright set to ZantaSoft.
  Flutter theme re-skinned (accent #25D366, dark background #16161C);
  About page branded (ZantaSoft copyright, fork source link, green banner).
  Workflow: "Build msi" step renames the dist exe to ZantaRemote.exe and
  passes --app-name ZantaRemote to preprocess.py; the template step mv was
  updated to match. APP_NAME "Zanta Remote" also makes is_custom_client()
  true, which disables the upstream update phone-home to api.rustdesk.com.
- Files changed: Cargo.toml, libs/hbb_common/src/config.rs (via submodule
  fork), res/icon.ico, res/icon.png, res/32x32.png, res/64x64.png,
  res/128x128.png, res/128x128@2x.png, res/logo.svg, res/logo-header.svg,
  res/tray-icon.ico, flutter/lib/common.dart, flutter/lib/desktop/pages/desktop_setting_page.dart,
  .github/workflows/flutter-build.yml, .github/workflows/zanta-windows.yml,
  ZANTA-BUILD.md
- Build date / workflow run: (fill in after the Actions run)
- MSI SHA-256: (fill in after download + re-hash in builds/)
- Status: CHECKPOINT until the boss tests it on a real Windows PC.
