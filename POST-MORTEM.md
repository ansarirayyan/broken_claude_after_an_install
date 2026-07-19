# Post-Mortem: Claude Code "native binary not installed"

**Date:** 2026-07-19 · **Machine:** Arch Linux laptop · **Status:** ✅ RESOLVED
(`claude --version` → `2.1.215 (Claude Code)`)

---

## TL;DR

Claude Code auto-updated to **v2.1.215** today (~12:10) **while the network was broken**
(the Docker gateway-IP collision). Its actual program binary ships as an **optional npm
dependency**, and optional-dependency download failures are **non-fatal** to npm — so the
update "succeeded" but the **265 MB native binary never downloaded**. The launcher stub
`bin/claude.exe` was left in place, producing `Error: claude native binary not installed`.
Reinstalling with the network healthy fetched the optional package and the postinstall
copied the real binary into place. **Fixed.**

---

## The thing that freaked me out: `claude.exe`

- It is **NOT a Windows file.** `file bin/claude.exe` →
  `ELF 64-bit LSB executable, x86-64 … for GNU/Linux` — a normal **Linux binary**, ~265 MB.
- The `.exe` suffix is just Claude Code's **cross-platform naming convention** for its
  native launcher. `package.json` declares `"bin": { "claude": "bin/claude.exe" }`, so the
  `claude` command *is* `bin/claude.exe` on every OS.
- Verdict: harmless, if confusingly named. Nothing to worry about.

---

## How the packaging works (and why it broke)

1. `@anthropic-ai/claude-code` (the package you install) is a **thin wrapper**.
2. The heavy program is delivered per-platform via **optional dependencies**:
   `claude-code-linux-x64`, `claude-code-darwin-arm64`, `claude-code-win32-x64`, etc.
3. On install, the **postinstall** (`install.cjs`) **copies the matching platform binary
   over `bin/claude.exe`** (as a hardlink — note link count 2 once healthy).
4. If the optional dep is **missing** (download failed, `--omit=optional`, or
   `--ignore-scripts`), `bin/claude.exe` stays a **placeholder stub**, and the launcher
   prints `native binary not installed`. A JS fallback exists (`cli-wrapper.cjs`) but is
   **not** invoked automatically.

Its own source says so:
> *"Normally the postinstall script copies the native binary over `bin/claude.exe`, so this
> file is never invoked. It exists for environments where postinstall doesn't run…"*
> — `cli-wrapper.cjs`

---

## Root-cause timeline (2026-07-19)

| Time | Event |
|------|-------|
| ~morning | **Docker gateway-IP collision** active: a compose bridge (`br-e47f…`, `172.20.0.1/16`) claimed the hotel gateway IP `172.20.0.1` → routed to loopback → **no IPv4 internet**. |
| ~12:10 | Claude Code **auto-updated to 2.1.215** during the outage (`install.cjs` timestamp). |
| ~12:10 | The optional native pkg `@anthropic-ai/claude-code-linux-x64` **failed to download**. npm treats optional-dep failures as **non-fatal**, so the update reported success. |
| after | Every `claude` launch → `native binary not installed`. `bin/claude.exe` was a stub. |
| — | `npm rebuild -g` did **nothing** — `rebuild` only re-runs build steps on *already-installed* packages; the native pkg was never installed. |
| ~12:21–12:22 | With the network **healthy** again, a forced reinstall fetched the optional pkg; postinstall copied the **265 MB** binary over `bin/claude.exe`. ✅ |

---

## Did installing opencode cause this?

**Not directly.** The direct trigger was the **failed optional-dependency download during
the network outage**, not opencode.

- opencode's plausible footprint: it likely dragged in the **bleeding-edge `Node v25.8.2`**
  now on this machine. That did **not** cause this specific error (the error is a *missing*
  package, not a version incompatibility).
- Cannot 100% rule out opencode nudging an npm reconcile, but all the hard evidence
  (clean npm config, missing optional dep, update timestamp landing inside the outage
  window) points to **update-during-broken-network**.
- ⚠️ Note for later: Node 25 is **non-LTS / bleeding-edge**. If other tooling acts up,
  consider dropping to an LTS Node (22 or 24).

---

## The fix (what actually worked)

Preconditions — network verified healthy first:
- `ip route get 172.20.0.1` → `dev wlan0` (collision cleared)
- `ping 1.1.1.1` → 26 ms, 0% loss
- npm registry reachable → HTTP 200

Then a **forced reinstall** (run in a normal terminal, single-line — this terminal mangles
wrapped pastes):
```
npm install -g @anthropic-ai/claude-code --force
```
If `--force` won't re-pull the "already satisfied" optional dep, do a clean reinstall:
```
npm uninstall -g @anthropic-ai/claude-code
```
```
npm install -g @anthropic-ai/claude-code
```

---

## Verification (2026-07-19, post-fix)

- `claude --version` → **`2.1.215 (Claude Code)`** ✅
- `file …/claude-code/bin/claude.exe` → **ELF 64-bit, ~265 MB** ✅
- `…/claude-code/node_modules/@anthropic-ai/claude-code-linux-x64` **present** ✅

---

## Prevention / fast recovery next time

1. **Don't update Claude Code (or anything) while the network is broken.** If an
   auto-update lands during an outage, just reinstall once you're back online.
2. **Sanity-check the binary is real, not a stub:**
   ```
   file ~/.npm-global/lib/node_modules/@anthropic-ai/claude-code/bin/claude.exe
   ```
   Healthy = `ELF … x86-64`, ~265 MB. Broken = a tiny placeholder.
3. **One-liner repair:** `npm install -g @anthropic-ai/claude-code --force`
4. Remember the DNS-name of the culprit optional pkg: `@anthropic-ai/claude-code-linux-x64`.
