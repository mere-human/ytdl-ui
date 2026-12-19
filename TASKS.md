# Task list

Prioritized backlog for **ytdl-ui**. Agents: pick the next open item (or a coherent subset) from the highest priority group that has unfinished work.

**Status markers:**
- `[ ]` — not started
- `[~]` — in progress (work begun, but at least one subtask is still open)
- `[✓]` — done (only mark a task `[✓]` when **every** subtask is also `[✓]`)

Never mark a parent task `[✓]` while any of its subtasks remain unchecked — use
`[~]` instead until they are all done.

See also: [Agent guide](AGENTS.md) · [README](README.md)

---

## P1 — Foundation

Core backend and UI responsiveness. Unblocks everything else.

- [✓] **Migrate to yt-dlp**
  - [✓] Replace all `youtube-dl` CLI invocations with `yt-dlp`
  - [✓] Update README and user-facing strings
  - [✓] Document yt-dlp install requirement (on PATH for dev)
- [✓] **Real download flow**
  - [✓] Remove `--help` placeholder; download with selected URL (and format when available)
  - [✓] Decode subprocess stdout/stderr as UTF-8 text before showing in UI
  - [✓] Reset app state to `init` on failure; surface stderr to the user
- [✓] **Graceful error when yt-dlp is missing**
  - [✓] Catch `FileNotFoundError` and show actionable message in the info panel
  - [✓] Add `requirements.txt` with yt-dlp dependency
- [✓] **Non-blocking UI**
  - [✓] Run check and download off the main thread (`threading` or `Popen` + polling)
  - [✓] Update UI only on the main thread (workers queue callbacks with `_post`)
  - [✓] Keep window responsive during long operations
  - [✓] Stream live status output during download (`Popen` line-by-line)
  - [✓] Update UI with the status output live
- [✓] **Bug: HTTP 429 on URL check**
  - [✓] Reproduce: paste a YouTube URL and check — `Unable to download webpage: HTTP Error 429: Too Many Requests`
  - [✓] Investigate yt-dlp mitigations (update yt-dlp, cookies from browser, retries/sleep, user-agent)
  - [✓] Surface clear, actionable guidance in the UI when rate-limited
- [✓] **Bug: UI is not focused after start**
- [✓] **Use a virtual environment**
  - [✓] Document creating/activating a venv in README (`python -m venv .venv`)
  - [✓] Note the required Python version — yt-dlp needs a newer Python than 3.10 for downloads to work; pin/document the minimum (3.11+; also pinned in `.python-version`)
  - [✓] Ensure `pip install -r requirements.txt` targets the venv
  - Moved up from P6: without this, downloads fail on Python 3.10 and can't be tested.

---

## P2 — Core download workflow

Minimum viable “check → pick → download” experience.

- [✓] **Format selection**
  - [✓] Parse `yt-dlp -F` output into a selectable list
  - [✓] Let user pick a format before download
  - [✓] Pass chosen format id to the download command
- [✓] **Output folder**
  - [✓] Add browse control for download directory
  - [✓] Pass output path to yt-dlp (`-o` or equivalent)
  - [✓] Sensible default (e.g. current directory or user Downloads)
  - [✓] Show the currently selected folder in UI
- [✓] **Download button state**
  - [✓] Disable when URL is empty or invalid
  - [✓] Disable while check or download is in progress
  - [✓] Re-enable appropriately on success or error
- [✓] **Stop/abort button**
  - [✓] Stop button appears only during a download; cancels the running yt-dlp process (`terminate()`, then `kill()` after a grace period).
  - [✓] Leaves partial `.part` files on disk and shows the path in the info panel.
  - [✓] Returns to the `info` state so the download can be retried without re-checking.
- [✓] **Cookies from browser (for rate limits / auth)**
  - [✓] Add a UI control to let the user opt in and choose a browser
  - [✓] Pass `--cookies-from-browser <browser>` to yt-dlp when set
  - [✓] Once available, re-add it as a suggestion in the HTTP 429 guidance
  - [✓] Allow selecting a manually downloaded cookie file

---

## P3 — Info panel

Make format lists and progress readable.

- [✓] **Scroll**
  - [✓] Replace single `ttk.Label` with `Text` + `Scrollbar` (or `ScrolledText`)
- [ ] **Copy from info panel**
  - [ ] Allow selecting and copying text (e.g. Ctrl+C, standard context menu)
- [✓] **Wrap text**
  - [✓] Enable word wrap for long lines in the info area
- [✓] **Live status while downloading**
  - [✓] Stream or poll yt-dlp output during download
  - [✓] Show progress/status updates in the info panel
- [ ] **Error styling**
  - [ ] Visually distinguish errors from normal output (e.g. color or tag)

---

## P4 — Media extras

Optional polish after the core flow works.

- [✓] **Thumbnail**
  - [✓] Fetch or extract thumbnail when video info is loaded
  - [✓] Display thumbnail in the UI
- [~] **Subtitles**
  - [✓] Optional subtitle download (UI toggle + yt-dlp flags)
  - [✓] Document subtitle language/options if applicable
  - [ ] Option to embed subtitles into the video file
- [~] **Readable format picker** *(replaces the raw `-F` combobox)*
  - [✓] Type / Quality / Container dropdowns (Video + Audio, Video only, Audio only; Best … Lowest)
  - [✓] Quality list built from the heights available for the video
  - [✓] Estimated download size next to the dropdowns
  - [✓] "Show all formats..." table to pick a raw format id
  - [ ] Show the generated yt-dlp `-f` string in the UI
  - [ ] Replace the raw `-F` text in the info panel with a readable summary

---

## P5 — Multiple downloads

- [ ] **Design**
  - [ ] Decide queue (one at a time) vs limited parallel downloads
  - [ ] Define UI for queue status and per-item progress
- [ ] **Implement**
  - [ ] Queue or manage multiple URLs/downloads
  - [ ] Correct button/state behavior with active queue

---

## P6 — Packaging & quality

Cross-platform release and test coverage (per [Agent guide](AGENTS.md)).

- [✓] **Refactor: separate UI from logic (separation of concerns)**
  - Split the single `main.py` into a **presentation layer** and a **domain/logic layer** so the two evolve independently — a classic *separation of concerns* / layered (Model–View) design.
  - [✓] Move pure, Tk-free logic (`parse_formats`, `format_id_from_label`,
    `is_rate_limited`, `is_valid_url`, `output_template`/`output_args`,
    `default_output_dir`, and the yt-dlp `subprocess` wrappers) into a
    logic/core module (e.g. `core.py` or a `downloader/` package).
  - [✓] Keep all Tk widget construction and callbacks in a UI module
    (e.g. `ui.py`), depending on the core module — not the reverse.
  - [✓] Reduce the `global current_state`/`_busy` usage by grouping app
    state into a small class or dataclass (per AGENTS.md conventions).
  - [✓] Keep `main.py` as a thin entry point that wires UI + core together.
  - [✓] Update tests to import from the new module(s); no behavior change.
  - Prefer an incremental refactor (extract logic first, then rehome UI) over a big-bang rewrite, per AGENTS.md.

- [✓] **Dependencies**
  - [✓] Add `requirements.txt` (or `pyproject.toml` when warranted)
  - [✓] Pin reasonable versions; keep runtime deps minimal
  - *venv moved to P1 (blocks running/testing downloads).*
- [~] **Testing**
  - [✓] Refactor so `main.py` can be imported without launching Tk (guard `Tk()`/`mainloop()` under `if __name__ == "__main__":` or a `main()` function) so logic is unit-testable
  - [✓] Set up pytest under `tests/` (`pytest.ini`, `requirements-dev.txt`)
  - [~] Unit tests: format parsing, format-id extraction, rate-limit detection (`tests/test_formats.py`)
    - [✓] URL validation and arg building
    - [ ] State transitions on check failure and download completion
  - [ ] Mock subprocess for downloader success/failure/partial output
  - [~] Integration or smoke tests for UI/threading where practical
    (UI smoke tests exist in `tests/test_ui.py`; the worker threads and
    UI queue aren't covered)
- [~] **PyInstaller distribution**
  - [✓] Build a Windows directory distribution with the app and standalone
    runtimes
  - [✓] Bundle yt-dlp and Deno so recipients do not need to install them
  - [✓] Document replacing the bundled yt-dlp executable manually
  - [ ] Produce the release zip (`dist/ytdl-ui.zip`, containing the `ytdl-ui/` folder) from the Windows build
    so it no longer needs a manual `Compress-Archive` step;
    update the README build section when done
  - [~] macOS directory build (`pyinstaller/build_mac.sh`, shared spec)
    - [✓] Produce `ytdl-ui.app` (tools resolve inside the bundle)
    - [ ] Code signing / notarization
    - [ ] Universal (`universal2`) binary; the release is Intel-only for now
      and relies on Rosetta 2 on Apple Silicon
  - [ ] Build with GitHub Actions
  - [ ] Verify the build on Linux
  - [~] Add an in-app yt-dlp updater that checks releases, downloads and verifies
    the executable, replaces it safely, and reports whether a restart is needed
    - [✓] Help > Update yt-dlp... checks the latest stable release,
      verifies `SHA2-256SUMS`, smoke-tests `--version`, swaps with rollback,
      and reports whether a restart is needed (`updater.py`)
    - [✓] Help menu checkbox: per-user folder (default) or replace the bundled copy
    - [✓] Quiet startup check hints at a newer yt-dlp in the status bar
    - [✓] Drop an older per-user copy after an app upgrade ships a newer yt-dlp
    - [✓] Build option to bundle an older yt-dlp for testing (`--yt-dlp-version`)
    - [~] Verify end-to-end in the built apps
      - [✓] macOS: real release download, checksum, swap into the per-user folder and the bundle;
        startup hint, update, check and download driven through `ui.py` with the bundle's tools
      - [ ] macOS: click through Help > Update yt-dlp... in the running `.app`
      - [ ] Windows build
  - [✓] Do not commit `dist/` or `build/` artifacts
  - [ ] Make `pyinstaller/build_exe.py` the only build entry point
    (`build_exe.py` already runs the build with the `.venv` interpreter)
    - [ ] Add a pinned `pyinstaller` to `requirements-dev.txt`
      instead of installing it unpinned on every build
    - [ ] Add `from __future__ import annotations` so an older system Python can start the script
    - [ ] Remove `build_mac.sh` and `build_windows.bat`
      (or reduce the `.bat` to a one-line call if double-click builds are wanted)
    - [ ] Update README, AGENTS.md and CLAUDE.md to the single command

- [ ] **Beta logging follow-ups**
  - [ ] Lower the logging level after beta builds
  - [ ] Add a setting to toggle logging

- [~] **App version**
  - [✓] CalVer (`YYYY.MM.DD`, `.N` for same-day releases) with `core.APP_VERSION` as the single source of truth
  - [✓] Status bar showing the app version and the yt-dlp version
  - [ ] Help > About dialog (app, yt-dlp, Deno, Python versions; Copy button) on a new menu bar
  - [✓] Write the version into the PyInstaller version-info resource

---

## P7 — Polishing & refinements

Optional refinements and follow-ups to features that already work. Not blocking
the core flow; pick these up once higher-priority groups are clear.

- [✓] **Handle video-only/audio-only format picks** *(refines P2 Format selection)*
  - A single video-only or audio-only format id downloads a silent or audio-only file.
  - [✓] Auto-combine (e.g. append `+bestaudio` to a video-only pick), or
  - [✓] ~~Warn the user before download when the pick is video-only/audio-only.~~
    Not needed: presets always merge audio and raw video-only picks auto-merge.
- [ ] **Full process-tree termination for Stop** *(follow-up to P2 Stop/abort)*
  - Today Stop signals only yt-dlp's own process. yt-dlp may spawn children (ffmpeg for muxing, deno for JS challenges) that can briefly outlive
  `terminate()`.
  - [ ] Kill the whole group/tree with platform-specific setup
    (`start_new_session=True` + `os.killpg` on POSIX;
    `CREATE_NEW_PROCESS_GROUP` / `taskkill /T` on Windows).
- [ ] **Make the format check cancellable** *(follow-up to P2 Stop/abort)*
  - The cancellation machinery in `run_download_live`/`stop_active_proc` is written to generalize.
  - [ ] Give `run_download` (the `-F` check) the same register/stop treatment so
    a long-running check can also be aborted.
- [✓] Bug: Info is not updated after the URL is changed.
- [✓] Bug: Pressing 'check' in built exe spaws a console window on Windows.
