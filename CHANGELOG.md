# Changelog

All notable changes to Local Github Library will be documented in this file.

## [0.4.3] - 2026-12-18

### Added

- Include archived repositories in keyword and topic searches, and mark archived
  repositories in result lists.

### Changed

- Improve digit entry in the note editor when no IME composition is active.
- Remove live character counting and reduce repeated note-editor UI updates
  while typing.
- Preserve Markdown line breaks as separate paragraphs when loading notes.
- Disable automatic text matching in editable result-count selectors.

## [0.4.2] - 2026-12-14

### Fixed

- Fall back to anonymous GitHub API requests when a saved sign-in token expires,
  so public repository searches can continue.
- Clear an expired secure-store or legacy token and show that public search
  remains available while private repository access requires signing in again.

### Changed

- Attach GitHub authorization per request and retry an unauthorized request once
  after switching away from the expired credential.

## [0.4.1] - 2026-11-27

### Added

- Add a configurable global restore hotkey, defaulting to `Ctrl+Shift+D`.
- Restore the window from taskbar or tray-minimized state through the global hotkey.
- Persist table column widths for Search, Rankings, and Favorites across restarts.
- Add the PolyForm Noncommercial 1.0.0 license and include it with distributed builds.

### Changed

- Make the visible table-column boundary itself the resize handle, avoiding an
  additional divider and color mismatch.
- Scope Windows startup registration to the installation directory so separate
  copies no longer remove each other's startup entries.

### Fixed

- Prevent an old generic startup entry from being reused by a different copy of
  the application.
- Keep column-width and hotkey settings compatible with existing app settings.

## [0.4.0] - 2026-11-24

### Added

- Add a complete local notes workspace alongside Search, Rankings, and Favorites.
- Organize notes with nested folders and long-press drag ordering.
- Save every note as a same-named Markdown file with its images in an `images`
  directory beneath the matching folder path.
- Support inline clipboard images, image copy, rich-text zoom, Ctrl+S, periodic
  auto-save, and image persistence inside the note body.
- Add bold text and six text-color choices, persisted with the note.
- Add encrypted notes using PBKDF2-SHA256 and AES-GCM; encrypted Markdown and
  image files remain unreadable without the note password.
- Add note and folder context menus for opening, saving, moving, deleting, and
  opening note files with external programs.
- Include notes, hierarchy, images, encrypted payloads, and rich-text metadata
  in `.ghconfig` exports.
- Add single-instance protection, verified atomic file replacement, automatic
  index backups, and recovery when the primary index is damaged.

### Changed

- Rename the visible workspaces to “查找”, “总榜”, “笔记”, and “收藏”.
- Move note directory management into compact inline actions and context menus.
- Replace flat note JSON storage with directory-based Markdown storage while
  retaining automatic migration from the 0.3.x format.
- Expose the current note directory as `GitHubReports/Notes`, with each note
  folder containing Markdown and an `images` directory.

### Fixed

- Preserve note images after save/reopen and keep encrypted image references
  resolvable only after unlocking the note.
- Normalize mixed pasted fonts while preserving intentional bold text and color.
- Prevent multiple application instances from writing the same local library.
- Prevent incomplete writes from replacing valid notes or the notes index.

## [0.3.1] - 2026-11-23

### Added

- Support long-press drag reordering for favorite folders in both directory lists.
- Persist folder order through the `SortOrder` field in `favorites.json`.
- Persist the left and right panel widths of all three workspaces between launches.
- Persist the main window size and maximized state.

### Fixed

- Wire drag events to the actual left-side `SearchDirectoryList` shown in the
  search workspace instead of only the separate favorites-page list.
- Preserve layout values when saving app settings or close behavior.

## [0.3.0] - 2026-11-20

### Added

- Add GitHub account sign-in with a Personal Access Token and authenticated
  repository search, including private repositories the signed-in account can access.
- Encrypt the saved token with Windows DPAPI for the current Windows user and
  exclude it from `.ghconfig` exports.
- Show the signed-in GitHub account in app settings and provide sign-out.
- Merge the authenticated accessible-repository inventory into keyword search to
  cover private repositories omitted from GitHub's repository search index.
- Add a complete Fine-grained Personal Access Token creation guide and official
  links to all localized READMEs.

### Changed

- Reuse authenticated GitHub requests for search, private README summaries, and
  other repository lookups.
- Preserve compatibility with `GITHUB_TOKEN` and `github-token.txt` as advanced
  configuration fallbacks.

## [0.2.7] - 2026-11-19

### Added

- Add an optional Windows startup registration controlled from app settings,
  disabled by default.
- Show a clickable note indicator before favorited repository names with notes.
- Support long-press drag reordering of repositories within a favorite folder,
  persisted in the local favorites data.
- Show a translucent repository card that follows the pointer while a favorite
  is being dragged.
- Reduce the favorite drag arming delay to 300 milliseconds.
- Animate affected favorite rows when reordering so the list slides smoothly.

### Changed

- Show the directory contents tab before search results and select it by default
  when entering My Favorites.

## [0.2.6] - 2026-11-06

### Added

- Add typo-tolerant search with a local technical vocabulary, Damerau-Levenshtein
  correction, and one bounded fallback query when exact results are insufficient.
- Add a multi-resolution application icon for the executable, windows, taskbar,
  and notification tray.

## [0.2.5] - 2026-11-06

### Added

- Add a central settings dialog for LLM, configuration import/export, and
  opening the local document library.
- Add configurable close behavior with tray-minimize, full exit, and an
  optional confirmation prompt on every window close.
- Add a “每次关闭窗口时都询问我” option directly to the close confirmation
  dialog and persist the default action selected there.

### Changed

- Simplify the header to the theme switch and a gear button.
- Remove the outer rounded container around the header action buttons.

## [0.2.4] - 2026-11-05

### Added

- Add, edit, view, and delete a local note for each favorited repository.
- Export all non-empty favorite notes as a timestamped UTF-8 TXT file.
- Delete favorite folders from each directory row with confirmation before
  removing the folder and its locally saved repositories and notes.

### Changed

- Publish reusable LLM packages separately from application versions.
- Application releases now contain only the standard package and executable;
  the large offline package and `.ghllm` asset are no longer uploaded per version.
- Center the layout reset control and favorite-folder row actions consistently.

## [0.2.3] - 2026-11-04

### Changed

- Applied a shared light/dark design system across the main workspaces and LLM
  settings dialog.
- Reworked workspace navigation, command bars, panels, tables, inputs, buttons,
  lists, empty states, focus states, and compact-window behavior.
- Added a runtime theme switch and updated the localized project screenshots.

## [0.2.2] - 2026-11-02

### Changed

- Search now uses GitHub topics first and falls back to repository names and
  descriptions instead of treating README mentions as primary matches.
- Candidate results require a whole-term or topic-domain match before they are
  sorted by Stars.
- Prefer repositories whose names or descriptions directly contain the query;
  redundant Topic and exact-name signals no longer let generic same-name
  repositories outrank a specific project description.
- Preserve GitHub's leading native match order and topic popularity as generic
  ranking signals while expanding metadata candidates for broader recall.
- Treat repositories whose names contain only the query terms as one diversity
  group, preventing generic same-name projects from filling several results.

### Fixed

- Sort the Star column by its numeric value instead of its comma-formatted
  display text.
- Sort the repository column by keyword match rank, while the Star column uses
  strict numeric Star ordering.
- Keep search relevance ranks unchanged when calculating the local weekly
  growth ranking.
- Restore the default relevance ordering and clear stale sort indicators when a
  new search starts.

## [0.2.1] - 2026-10-27

### Added

- Draggable single-line splitter controls for the three main workspaces.
- Compact rounded reset-layout icon button.
- Subtle gradient separator between the window title bar and content area.
- Horizontal separator between the application header and workspace tabs.

### Changed

- Restored visible panel borders with wider spacing around each splitter.
- Splitter lines are black only while dragging and return to gray on release.

## [0.2.0] - 2026-10-26

### Fixed

- Include the LLamaSharp CPU native runtime beside the self-contained executable.
- Configure the native library search directory before model initialization.
- Fail the Windows publish when required LLamaSharp runtime files are missing.
- Ignore language selectors, navigation lists and README alert blocks when
  extracting project summaries.
- Prevent the local model from echoing prompt instructions and output-format
  guidance into generated project summaries.
- Disable favorite actions when the selected repository already exists in the
  destination folder.
- Populate the Find-project destination folder list from the same saved folder
  data used by My Favorites.
- Vertically center the result-count and favorite-folder ComboBox contents.

### Added

- Optional local LLM package support using the `.ghllm` format.
- Embedded llama.cpp CPU inference runtime through LLamaSharp.
- Separate editable LLM prompt files with TXT import and export.
- Centered LLM settings dialog for model package and prompt management.
- Prompt-content-aware LLM result caching.
- SHA-256 validation and manifest validation for imported model packages.
- Qwen2.5 1.5B Instruct Q4_K_M package builder script.
- Streaming Chinese translation and summary generation in all repository detail views.
- Model package status and import UI.
- Graceful README-summary fallback when no LLM package is installed.

## [0.1.0] - 2026-10-26

### Added

- GitHub keyword repository search with configurable result count.
- Current Star ranking and locally calculated weekly growth.
- Full-site Star leaderboard with daily, weekly, monthly, two-month, half-year and yearly periods.
- Separate incremented and current Star leaderboard modes.
- Stable current-Star snapshots so count changes do not reshuffle the leading results.
- Saved leaderboard history in the leaderboard workspace.
- Favorite directory creation, renaming, deduplication and removal.
- GitHub search integrated directly into the favorites workspace.
- Batch favoriting of selected or all search results.
- Repository detail views for search results, favorites and leaderboard entries.
- README-based project summaries with metadata fallback.
- Local TXT reports using timestamp filenames.
- `.ghconfig` ZIP configuration export and safe import with automatic backup.
- Direct TLS connection handling for GitHub API requests.
- User-facing network diagnostics and error logs.
- Self-contained Windows x64 single-file build.
