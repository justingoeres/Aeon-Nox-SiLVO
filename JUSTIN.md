# Kodi skin customization plan

Target: macOS user `parents`, Kodi 21.3 (Omega), Kodi profile "parents" (autologin).
Skin in use: `addons/skin.aeon.nox.silvo-justin/`, a git checkout of `justingoeres/Aeon-Nox-SiLVO`
(branch `justin/omega` = upstream `v10.0.2` + 2 patches), with `upstream` = `mikesilvo164/Aeon-Nox-SiLVO`.

## Current state (as found 2026-12-07)

- **Fork shape:** about 150 lines inserted inline into `16x9/View_500_Icons.xml`. The same
  label/background block is copied 3× (itemlayout, focusedlayout, and the episodes focused
  layout). `addon.xml` is renamed.
- **How it "installs":** the fork keeps upstream's id `skin.aeon.nox.silvo` with version
  `9.99.3`. Kodi loads the highest version of a duplicated id, so the fork shadows the stock
  9.1.3 copy (`kodi.log`: "already present with higher version 9.99.3").
- **Why upstream doesn't win:** auto-update is on globally (`general.addonupdates=0`), but
  `Addons33.db.update_rules` pins `skin.aeon.nox.silvo` (rule 1 = don't auto-update). The repo
  offers 10.0.3. If that pin is ever cleared, Kodi installs 10.0.3 > 9.99.3 and the
  overlays silently vanish.
- **Repo noise:** `16x9/script-skinviewtypes-includes.xml` shows as modified. It's
  *generated at runtime* by script.skinvariables when you pick views, so it isn't part of the
  patch.
- **Leftovers:** `addons/skin.aeon.nox.silvo copy/` (8.1.0), `addons/skin.aeon.nox.silvo/`
  (9.1.3), `addon_data/skin.aeon.nox.silvo.justin/` (a past rename attempt).

## Objective 1: durable customization

**Verdict:** a fork is the right (and only) mechanism. Kodi skins have no extension or
override layer: no add-on can inject controls into another skin's view containers. What we
can fix is *how big and how scattered* the fork is, and how it's installed.

### 1a. Shrink the patch to near-zero conflict surface

- Create a new file, `16x9/Includes_Justin.xml`, holding parameterized includes such as
  `<include name="Justin_DurationBadge">` (params: border size, width) and the playback
  overlay in Objective 2.
- Register it with **one line** in `16x9/Includes.xml` (`<include file="Includes_Justin.xml"/>`).
- Reduce `View_500_Icons.xml` to 3 one-line `<include content="Justin_DurationBadge">` calls,
  placed just before each layout's watched-overlay image.
- Upstream reworks of View_500 then cost re-placing 3 lines, not re-porting 150. New files
  never conflict.

### 1b. Give the fork its own identity (recommended)

- Change the id to `skin.aeon.nox.silvo.justin`, the folder to match, and the version to
  track upstream (`10.0.3`).
- Stock and fork then coexist. Upstream updates can't shadow the fork. The fallback is
  "Settings → Skin → pick stock", with no file surgery.
- **Cost:** skin settings and skinshortcuts data are keyed by skin id, so migrate them once:
  - copy `addon_data/skin.aeon.nox.silvo/settings.xml` → `.../skin.aeon.nox.silvo.justin/`
  - copy `script.skinshortcuts/skin.aeon.nox.silvo.properties` → `...silvo.justin.properties`
  - test helper add-ons that might sniff the skin id
- **Alternative if that test goes badly:** keep the shared id, keep the pin, and set the
  version to `<upstream>.99`.

### 1c. Make updating a one-command routine

- Patch-stack workflow, no merges and no force-pushes. For each upstream release, cut a new
  branch `justin/v10.0.3` from the upstream tag and cherry-pick the 2–3 fork commits.
  Old branches stay as history.
- Add a `justin-update.sh` (or `justfile`) to the repo that:
  1. fetches upstream
  2. branches from the newest tag
  3. cherry-picks the patch commits
  4. runs `xmllint --noout` on changed XML
  5. triggers `ReloadSkin()` in a running Kodi (JSON-RPC, if the web server is on)
- Gitignore or `git update-index --skip-worktree` the generated
  `script-skinviewtypes-includes.xml`.
- Delete the leftovers listed above.

## Objective 2: runtime / finish-time toast on playback

### Recommended: skin-side, all in new files except one timer

- **New dialog** `16x9/custom_1199_JustinRuntime.xml`:
  - A `type="dialog"` window with a `<visible>` condition auto-opens and closes itself.
    Upstream's `custom_1134_PausedOverlay.xml` does exactly this, so use it as the template.
  - Labels: `$INFO[Player.Duration]` and "ends at `$INFO[Player.FinishTime]`".
  - Fade in/out via `WindowOpen` / `WindowClose` animations.
- **Timer:** append a block to `16x9/Timers.xml` (Kodi 20+ skin timers):
  - name `justin_runtime`
  - `<start reset="true">` on `Player.HasVideo + VideoPlayer.IsFullscreen`
  - `<stop>` when `Skin.TimerElapsedSecs(justin_runtime) >= 6`
  - the dialog's visible condition is `Skin.TimerIsRunning(justin_runtime)`
- **Scope to the folder:**
  `String.StartsWith(Player.FolderPath,/Users/parents/Documents/Kodi Media/)` or a
  similar check, in the visible condition.
- **Decided (2026-12-07):** show both total runtime and finish time, and show it on resume
  too. The timer's start condition fires on every playback start, resumes included, and
  `FinishTime` comes from the remaining time, so it's correct mid-file.

### Alternative: Python service add-on (skin-independent)

- `service.justin.runtimetoast` hooks `xbmc.Player.onAVStarted` and shows an
  `xbmcgui.WindowXMLDialog` (or a plain notification).
- **Pro:** survives any skin, including switching skins.
- **Con:** a second artifact to install and version, Python API churn between Kodi
  releases, and styling that doesn't match the skin.
- Worth it only if you expect to leave Aeon Nox.

## Upstream reality check

- **Upstream moved:** `mikesilvo164/Aeon-Nox-SiLVO` is now `MikeSiLVO/skin.aeon.nox.silvo`,
  and `upstream/main` is 12.0.0~alpha1 (`xbmc.gui` 5.19, a future Kodi).
- **Kodi 21 (Omega, `xbmc.gui` 5.17) line:** tagged up to `v10.0.2`. The official repo serves
  10.0.3, which has no tag in git.
- **So:** while this machine stays on Kodi 21, upstream churn on your base is near zero, and
  the real update event is the Kodi 22 upgrade. That's when the 1a/1c work pays off.
- **Kodi versions (checked 2026-12-07):**
  - Installed: 21.3 Omega, via Homebrew cask `kodi`. This is the latest *stable* release
    (2025-10-31).
  - Kodi 22 "Piers": 22.0rc2 (2026-11-10), `xbmc.gui` 5.18. The skin's `v11.0.0-beta*` tags
    (beta9 on 2026-12-04) target it.
  - Kodi master is `xbmc.gui` 5.19, which upstream `main` (12.0.0~alpha1) already targets.
- **Decision:** stay on 21.3 and build on `v10.0.2`. When Piers goes final, run
  `brew upgrade --cask kodi`, then port the patch to the skin's v11.0.0 tag. That port is the
  first real run of the 1c script.

## Workflow

- Dev clone: `/Users/justin/Projects/kodi/skin` (account `justin`), branch off
  `justin/omega`.
- Edit and lint here, push a branch to `origin`, then
  `git fetch && git switch <branch>` in the `parents` checkout, and `ReloadSkin()` /
  restart Kodi.

## Execution order

1. ✅ Backup at `~parents/kodi-backups/kodi-2026-12-07-pre-durable.tgz` (excludes Thumbnails, addon
   package cache, `.git`). Generated views file hidden with `git update-index --skip-worktree`
   in the parents checkout.
2. ✅ 1a: badge moved to `Includes_Justin.xml`; `View_500_Icons.xml` = upstream + 2 include lines.
   Dropped a dead copy in the genres layout and a double-drawn filename bar on the focused
   tile (that bar is now lighter, as upstream intends). **Needs TV check.**
3. ✅ Objective 2 done and verified on screen 2026-12-08: full-width top banner
   (`custom_1190_JustinRuntime.xml`) styled like the seek bar. "Length" left, "Ends at" right,
   theme-colored times, font16_title. 2 timers in `Timers.xml` (once per file, re-arms on stop),
   scope expression in `Includes_Justin.xml` (files under `/Documents/Kodi Media/`).
   Dev loop: `~justin/Projects/kodi/bin/deploy.sh` (bundle → parents checkout → F5 =
   `ReloadSkin()` via JSON-RPC).
4. ⏳ 1b id rename + settings migration. Verify settings and menus survive.
5. ⏳ 1c script, first real use = port to skin v11 when Kodi 22 Piers is final.

Steps 2–4 need eyes on screen. Run Claude in the `parents` session (or keep SSH and have
Justin look at the TV) and reload with `ReloadSkin()` after each edit. Kodi must be closed
only when editing `guisettings.xml`, not for skin XML.
