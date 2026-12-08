# Justin's Aeon Nox: SiLVO fork

Where this runs: Kodi 21.3 (Omega) on this Mac, run from the macOS user `parents` (no TV;
it is a desktop app). Kodi profile "parents", chosen at the
Kodi login screen (not autologin; `userdata/profiles/parents/`). Kodi often runs windowed, so
layouts are judged at window size.

Live skin: `~parents/Library/Application Support/Kodi/addons/skin.aeon.nox.silvo-justin/`, a slim
(blobless, single-branch) clone of `justingoeres/Aeon-Nox-SiLVO`, branch `justin/omega` (`justin/omega-durable` was merged into it 2026-12-08).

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
  times). It shows for 6s whenever a video from `/Documents/Kodi Media/` starts or resumes
  (Play Random included, since it plays the real file).
  - Skin timers re-check their start condition every frame, so the window property
    `Justin.RuntimeShownFor` latches the banner to once per file. A second timer clears it
    when playback stops.
- **Auto-hide** reuses upstream's "Hide Main Menu elements when pressing back" setting
  (`Home.Hide`): Back hides the menu, 10s of idle hides it, any key or mouse move brings it back.
- **Play Random button:** only shows in `Kodi Media/movies/` while a folder tile is selected.
  Down from the bottom row reaches it. It always plays from `movies/Random/`, whichever
  folder is selected.

## Outside this repo

Everything below is in the private repo `justingoeres/kodi` (`~justin/Projects/kodi`), which
holds this skin clone as an ignored `skin/` folder.

- **Play Random add-on:** `plugin.video.justin.random/` there; installed as a plain copy in
  `addons/plugin.video.justin.random` (not git). `bin/deploy.sh` ships it with the skin.
  - Called as `RunPlugin(plugin://plugin.video.justin.random/?path=<url-encoded folder>)`.
  - Picks randomly among the folder's unwatched videos, or among all if every one is watched.
  - Hands the real file to Kodi's player, so Kodi marks it watched and stores resume points
    as if it were clicked. (Before 1.1.0 it returned the file via `setResolvedUrl` from a
    `PlayMedia(plugin://…)` call, and Kodi credited those plays to nothing.)
- **Config files** in `config/`, mirroring `userdata/`; sync with `bin/kodi-config.sh pull|push`:
  - `keymaps/global.xml`: `\` fullscreen, **F5** = `ReloadSkin()`, **F6** = `UpdateLocalAddons`.
  - `profiles/parents/addon_data/script.skinshortcuts/`: the main menu, including the RANDOM
    item (`RunPlugin(plugin://…Random%2F)` in `mainmenu.DATA.xml`, background in
    `skin.aeon.nox.silvo.properties`). Keyed by skin id `skin.aeon.nox.silvo`, so keep that id.
  - `profiles/parents/addon_data/skin.aeon.nox.silvo/settings.xml`: skin settings, e.g.
    `Home.Hide` = on.
- **Kodi-wide settings** (in `guisettings.xml`, listed in `config/README.md` rather than mirrored):
  - `debug.screenshotpath` = `~parents/kodi-backups/shots/` (kept on purpose, decided 2026-12-08).
    Kodi ships it empty and opens a folder picker on the first screenshot. Setting it lets
    JSON-RPC `Input.ExecuteAction {"action":"screenshot"}` capture silently for verification.
  - Web server on port 8080 with **authentication on** (2026-12-08). User `kodi`, password in
    1Password (`Claude` vault, "Kodi web server (parents)"). No phone app uses this Kodi; the phone remote is for the separate media-center Kodi.
  - Raw TCP JSON-RPC on port 9090 listens on localhost only and needs no login. Scripts on this
    Mac use it: `printf '<json>' | nc -w 3 127.0.0.1 9090`.
  - **Never change `services.webserver*` settings through port 8080.** Kodi restarts the web
    server inside that request and crashes. Use port 9090, or the Settings screen.
- **Generated file:** `16x9/script-skinviewtypes-includes.xml` is rewritten by
  script.skinvariables, and hidden with `git update-index --skip-worktree` in the live
  checkout. That flag is per-clone, so set it again after any fresh clone.

## Workflow

- **Edit:** work in the dev clone, lint with `xmllint --noout`, commit.
- **Deploy:** `~justin/Projects/kodi/bin/deploy.sh`.
  - It bundles only the commits the live checkout is missing (`live HEAD..branch`), fetches
    them on `parents` over SSH, fast-forwards, and presses F5 over JSON-RPC (port 9090).
  - It works without GitHub, so it's fine over SSH where the keychain is locked.
  - Never bundle the full branch. It's about 900 MB of history; on 2026-12-08 that bloated the
    live clone to 7.7 GB and filled the disk.
- **Verify without looking at the screen** (all JSON-RPC via port 9090):
  - Move focus with JSON-RPC `Input.Down` / `Input.Up`.
  - Check `System.CurrentControlId` via `XBMC.GetInfoLabels`.
  - Capture with `Input.ExecuteAction {"action":"screenshot"}`, which writes to
    `~parents/kodi-backups/shots/`.
- **Add-on changes:** `deploy.sh` copies the add-on when it changed and presses F6. If Kodi
  shows it disabled afterwards, re-enable with `Addons.SetAddonEnabled`.
- **Config changes** (menu, keymap, skin settings): edit in Kodi, then `bin/kodi-config.sh pull`
  and commit; or edit `config/` and `push`.
- **Rollback:** in the live checkout, `git checkout d8ee8323` (the pre-2026-12-08 fork; `e71a06644^1`), then F5.
  Return with `git switch justin/omega`.

## Open items

- **Future enhancement:** make the Play Random button play from the *selected* folder
  instead of always `movies/Random/` (pass `$INFO[Container(500).ListItem.FolderPath]`,
  URL-encoded, as `?path=`). Not needed today.
1. **1c: Kodi 22 upgrade.**
   - **Trigger:** when Piers goes final, `brew upgrade --cask kodi`.
   - **Port:** branch from the skin's `v11.0.0` tag and cherry-pick the `d8ee8323..justin/omega` (non-merge)
     commits. Conflicts can only occur in the upstream files listed above. Keep
     `addon.xml` at version `99.x` (see Decisions).
2. **SSH key.** Remove `justin`'s key from `~parents/.ssh/authorized_keys` when the skin work
   is done.

## Decisions

- **Fork vs. add-on:** Kodi has no skin extension layer, so a fork is the only way to change
  views. Keep the fork small, with everything possible in new `Justin` files.
- **Play glyph:** neither Bebas Neue (menu font) nor Roboto Condensed contains ▶, and Kodi
  never substitutes characters from another font. Bebas Neue's license is unclear and the fork
  is public, so no modified font ships. The button uses the `osd/buttons/play.png` image
  instead, and the menu item is plain "RANDOM".
- **No "Enter plays random" on the folder:** Kodi 21 ignores a skin's `<onclick>` on media
  lists (`CGUIBaseContainer::OnClick`), so the button below the wall is the substitute.
- **Fork keeps upstream's add-on id, at version `99.0.0`** (decided 2026-12-08, instead of
  step 1b's rename to `skin.aeon.nox.silvo.justin`). With the shared id, Kodi would offer
  the official repo's release (10.0.3) as an "update" over a lower-numbered fork. At 99.0.0
  no real release is ever newer, so no settings migration is needed. The update pin in
  `Addons33.db.update_rules` stays as a second layer. The only thing given up is running
  stock and fork side by side; git rollback covers that. The 2024 rename attempt is
  archived on branch `archive/nexus-id-rename-stash`.
- **Kodi version:** stay on 21.3 (latest stable, checked 2026-12-07) until Piers is final.
