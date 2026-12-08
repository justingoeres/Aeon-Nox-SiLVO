# Justin's Aeon Nox: SiLVO fork

Where this runs: Kodi 21.3 (Omega) on this Mac, run from the macOS user `parents` (no TV;
it is a desktop app). Kodi profile "parents", chosen at the
Kodi login screen (not autologin; `userdata/profiles/parents/`). Kodi often runs windowed, so
layouts are judged at window size.

Live skin: `~parents/Library/Application Support/Kodi/addons/skin.aeon.nox.silvo-justin/`, a slim
(blobless, single-branch) clone of `justingoeres/Aeon-Nox-SiLVO`, branch `justin/omega-durable`.

- **Base:** upstream tag `v10.0.2`.
- **Upstream remote:** `MikeSiLVO/skin.aeon.nox.silvo` (renamed from `mikesilvo164/Aeon-Nox-SiLVO`).
- **Dev clone:** `~justin/Projects/kodi/skin` (the full-history copy, which has `upstream`).

## What's customized

| Feature                        | Where it lives                                                                                                                        |
| :----------------------------- | :------------------------------------------------------------------------------------------------------------------------------------ |
| Duration badge on Video Wall   | `Includes_Justin.xml` → `Justin_DurationBadge`; 2 include calls in `View_500_Icons.xml`                                               |
| Runtime / "Ends at" banner     | `custom_1190_JustinRuntime.xml` + timers `justin_runtime[_rearm]` in `Timers.xml`                                                     |
| Home menu auto-hide (10s idle) | timer `justin_home_autohide` in `Timers.xml`                                                                                          |
| Play Random button under wall  | `Includes_Justin.xml` → `Justin_PlayRandomButton` / `Justin_PlayRandomDown`; 1 line each in `View_500_Icons.xml` and `MyVideoNav.xml` |
| Scope (which folder/playback)  | expressions `Justin_RuntimeToastScope`, `Justin_PlayRandomHere` in `Includes_Justin.xml`                                              |

**Upstream files touched** (the whole conflict surface for a rebase onto a new upstream tag):

- `Includes.xml`: 1 line, `<include file="Includes_Justin.xml" />`.
- `View_500_Icons.xml`: 2 badge includes, plus `<ondown>500</ondown>` replaced by
  `<include>Justin_PlayRandomDown</include>`.
- `MyVideoNav.xml`: 1 line, `Justin_PlayRandomButton`, right after the `gradient_floor.png`
  image. It must come after that image, or the gradient dims the button.
- `Timers.xml`: 3 timers appended at the end.
- `addon.xml`: name, version and news.

### Notes on the features

- **Banner:** a full-width top bar (the flipped `bottombar.png`, `font16_title`, theme-colored
  times). It shows for 6s whenever a video from `/Documents/Kodi Media/` (or from the Play
  Random add-on) starts or resumes.
  - Skin timers re-check their start condition every frame, so the window property
    `Justin.RuntimeShownFor` latches the banner to once per file. A second timer clears it
    when playback stops.
- **Auto-hide** reuses upstream's "Hide Main Menu elements when pressing back" setting
  (`Home.Hide`): Back hides the menu, 10s of idle hides it, any key or mouse move brings it back.
- **Play Random button:** only shows in `Kodi Media/movies/` while a folder tile is selected.
  Down from the bottom row reaches it.

## Outside this repo (not versioned here)

- **Play Random add-on:** `plugin.video.justin.random`.
  - Source: `~justin/Projects/kodi/plugin.video.justin.random` (local git, not yet pushed).
  - Installed: `addons/plugin.video.justin.random`.
  - Called as `plugin://plugin.video.justin.random/?path=<url-encoded folder>`.
  - Prefers Kodi-unwatched files, plus its own history in
    `addon_data/plugin.video.justin.random/history.json`. Plays through a plugin URL are
    recorded against the plugin URL, not the file.
- **Main menu "RANDOM" item:** skinshortcuts data in
  `userdata/profiles/parents/addon_data/script.skinshortcuts/`.
  - `mainmenu.DATA.xml`: the item, `PlayMedia(plugin://…Random%2F)`.
  - `skin.aeon.nox.silvo.properties`: the background (labelID `random`, same folder as
    SEXYTIMES).
  - Both are keyed by skin id, so they need migrating in step 1b below.
- **Keymap:** `userdata/keymaps/global.xml`.
  - `\` toggles fullscreen.
  - **F5** = `ReloadSkin()`.
  - **F6** = `UpdateLocalAddons`.
- **Kodi settings changed:**
  - Skin setting `Home.Hide` = on.
  - `debug.screenshotpath` = `~parents/kodi-backups/shots/` (kept on purpose, decided 2026-12-08).
    Kodi ships it empty and opens a folder picker on the first screenshot. Setting it lets
    JSON-RPC `Input.ExecuteAction {"action":"screenshot"}` capture silently for verification.
  - The web server is on, port 8080, **no authentication**.
- **Generated file:** `16x9/script-skinviewtypes-includes.xml` is rewritten by
  script.skinvariables, and hidden with `git update-index --skip-worktree` in the live
  checkout. That flag is per-clone, so set it again after any fresh clone.

## Workflow

- **Edit:** work in the dev clone, lint with `xmllint --noout`, commit.
- **Deploy:** `~justin/Projects/kodi/bin/deploy.sh`.
  - It bundles only the commits the live checkout is missing (`live HEAD..branch`), fetches
    them on `parents` over SSH, fast-forwards, and presses F5 over JSON-RPC.
  - It works without GitHub, so it's fine over SSH where the keychain is locked.
  - Never bundle the full branch. It's about 900 MB of history; on 2026-12-08 that bloated the
    live clone to 7.7 GB and filled the disk.
- **Verify without looking at the screen:**
  - Move focus with JSON-RPC `Input.Down` / `Input.Up`.
  - Check `System.CurrentControlId` via `XBMC.GetInfoLabels`.
  - Capture with `Input.ExecuteAction {"action":"screenshot"}`, which writes to
    `~parents/kodi-backups/shots/`.
- **Add-on changes:** rsync into `addons/`, press F6, then `Addons.SetAddonEnabled` if the
  add-on is new.
- **Rollback:** in the live checkout, `git switch justin/omega`, then F5.

## Open items

1. **Push to GitHub.** Push `justin/omega-durable` (about 15 commits ahead of origin). Put
   `~justin/Projects/kodi` (plugin, `bin/deploy.sh`) into its own private repo.
2. **Cleanup, once happy:**
   - `~parents/kodi-backups/skin.aeon.nox.silvo-justin.full-2026-12-07` (~975 MB).
   - `kodi-2026-12-07-pre-durable.tgz` (685 MB, the pre-change rollback point).
   - `addons/skin.aeon.nox.silvo copy` (8.1.0) and `addons/skin.aeon.nox.silvo` (stock 9.1.3).
   - The `.bak` files in `kodi-backups/`.
3. **Web server authentication.** Turn it on, and keep the credentials in 1Password for
   `deploy.sh` and the JSON-RPC calls.
4. **1b: give the fork its own add-on id** (`skin.aeon.nox.silvo.justin`).
   - **Today:** the fork reuses upstream's id with a fake higher version (`9.99.4`). That
     only works because `Addons33.db.update_rules` pins `skin.aeon.nox.silvo` against
     auto-update. If the pin is cleared, the repo's 10.0.x install wins and every
     customization disappears.
   - **Migration:** copy the skin's `settings.xml` and the skinshortcuts `.properties` to the
     new id, then restart Kodi.
5. **1c: Kodi 22 upgrade.**
   - **Trigger:** when Piers goes final, `brew upgrade --cask kodi`.
   - **Port:** branch from the skin's `v11.0.0` tag and cherry-pick the `justin/omega-durable`
     commits. Conflicts can only occur in the upstream files listed above.
6. **SSH key.** Remove `justin`'s key from `~parents/.ssh/authorized_keys` when the skin work
   is done.
7. **Merge.** Merging `justin/omega-durable` into `justin/omega` is Justin's call.

## Decisions

- **Fork vs. add-on:** Kodi has no skin extension layer, so a fork is the only way to change
  views. Keep the fork small, with everything possible in new `Justin` files.
- **Play glyph:** neither Bebas Neue (menu font) nor Roboto Condensed contains ▶, and Kodi
  never substitutes characters from another font. Bebas Neue's license is unclear and the fork
  is public, so no modified font ships. The button uses the `osd/buttons/play.png` image
  instead, and the menu item is plain "RANDOM".
- **No "Enter plays random" on the folder:** Kodi 21 ignores a skin's `<onclick>` on media
  lists (`CGUIBaseContainer::OnClick`), so the button below the wall is the substitute.
- **Kodi version:** stay on 21.3 (latest stable, checked 2026-12-07) until Piers is final.
