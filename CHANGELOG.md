# Changelog

## [Unreleased]

### CI
- The Windows build now installs the previous release, saves test records in it, upgrades, and checks that the records are unchanged. It repeats the check after a repair and after an uninstall.
- Updated build and test tools: `@playwright/test` 1.66.1, `@tailwindcss/vite` 4.3.5, `@types/node` 26.6.12, `@types/react` 19.3.4, `@vitejs/plugin-react` 6.4.0, `concurrently` 10.1.0, `tailwindcss` 4.3.5, `tsx` 4.23.18 and `typescript` 7.1.2.
- Updated build and test tools to new major versions: `vitest` 5.1.2. No app code changed.

## [1.3.6] - 2027-01-01

### Security
- Updated Electron from 45.8.2 to 45.8.3.
- Patched packages used to build and package the app: `minimatch` 11.0.31, `tar` 8.2.3 and `js-yaml` 4.3.3.
- The npm audit reports no known vulnerabilities.

### CI
- Test installers built by GitHub are uploaded only on manual runs, kept for 1 day at most, and deleted when a newer one replaces them or a release is published. Release downloads are unchanged.

## [1.3.5] - 2026-12-27

### Security
- Updated Electron from 43.x to 45.8.2. Support for Electron 43 is scheduled to end on January 4, 2027.
- Patched Electron Builder's packaging dependencies: `minimatch` 11.0.13, `tar` 8.1.8, `cross-spawn` 7.1.2 and `semver` 7.8.6. Updated `node-gyp` to 13.2.0, which `tar` 8 requires for native-module builds.
- Updated Vite, `es-toolkit` 1.53.1 and `postcss-selector-parser` 6.1.6.
- Updated the pinned setup-node and release-publishing GitHub Actions.
- Updated `better-sqlite3` from 12.x to 13.2.0. It ships one Windows binary that works across Node.js and Electron versions, so builds no longer recompile it for each Electron release. Existing data files open unchanged.
- Installing or testing from source now requires Node.js 22 or later.

## [1.3.4] - 2026-11-29

### Changed
- Updated `@hookform/resolvers` to 7.0.10, `lucide-react` to 1.84.0, and `recharts` to 3.11.3.
- Pinned GitHub Actions to verified release commit SHAs.

### Validation
- The updated lockfile reports zero npm audit vulnerabilities. Windows installer and application checks are configured to run on the pull request.

## [1.3.3] - 2026-11-29

### Security
- Added targeted overrides for Electron Builder's `minimatch` chain, Tailwind's `postcss-selector-parser` chain, and Drizzle Kit's retired ESM loader (aliased to `tsx`); kept the existing `keyv` and `cacheable-request` pins.

### Changed
- Refreshed the outdated React/UI dependencies with in-range patch and minor updates.
- Updated build and release workflows to Node.js 22 to match the Electron toolchain's declared runtime.
- Preserved prior GitHub releases during publishing instead of automatically pruning release history.
- Set the custom app icon explicitly for the packaged executable and NSIS installer/uninstaller.

### Documentation
- Updated the README version, installer filename, and Node.js prerequisite.

### Validation
- `npm audit` reports zero vulnerabilities; all 53 tests, the TypeScript check, and production build pass.

## [1.3.2] - 2026-11-26

### Added
- **Skip this occurrence** on a recurring project's Overview tab. After confirmation, the open deadlines are marked skipped, the occurrence is closed as cancelled, and the next occurrence is scheduled for a date after the skipped one (never in the past). Nothing is deleted. Skipped deadlines show as "Skipped" on Schedule under Show completed. Skipping is refused, changing nothing, if the project is not recurring, has no interval, or has no open deadline.

### Changed
- Schedule no longer lists open deadlines and stages of projects that are cancelled or completed, matching Today. They remain visible on that project's own Dates tab.

### Testing
- Four unit tests for skipping and an end-to-end test that skips from the project page.

## [1.3.1] - 2026-11-26

### Added
- Build-and-test workflow for pull requests: builds the Windows installer and checks silent install, launch and uninstall. It publishes nothing; releases still come from `v*` tags.
- End-to-end tests for upgrading a 1.2.x file and for completing items on Today.

### Fixed
- Completing a deadline on Today or Schedule could leave it showing as open and overdue. For a recurring project whose next occurrence could not be created (for example no recurrence interval set), the completion was saved but the screens were not refreshed. The next-occurrence step can no longer fail a completion, and the screens now always re-read the saved data. An end-to-end test covers completing items on Today and checking Schedule.

## [1.3.0] - 2026-11-25

Phases 2 to 5 of the structure redesign. Opening an older file upgrades it to schema version 2 after making an automatic backup.

### Added
- **Today** page replaces the Dashboard: overdue items, the next 7 days (complete or snooze in place), active projects with no dates, and ideas waiting to be promoted.
- **Schedule** page replaces Deadlines. Deadlines and dated project stages appear together in an Agenda or a Month calendar, with search and project, priority and completed filters. The same Agenda/Calendar view appears on each project's Dates tab.
- **Project page** (`/projects/:id`) replaces the nine-field edit dialog. Title, status, type and outlet save as you edit; stage details, description, notes, recurrence and history live on the page.
- **Per-project stage sequences.** Every project owns its stages: add, rename, reorder, set due dates and notes, delete. Start from a template, add stages from another template later, or save a project's stages as a new template.
- **Stage templates** in Settings: create, rename, edit, reorder, choose the default.
- **Promote** button on ideas (also on Today). Promoting creates the project, moves the idea to Developing, and opens the project. Promoting twice opens the existing project.
- **Mark published** banner when a project's last stage is complete: sets the project completed, the idea published, and logs publication history.
- **Projects list** (default) with stage progress and next due date, plus the Board view; completed and cancelled projects are hidden by default.
- **Publications** are now real records with a master/detail page: rename, guidelines link, rate, notes, projects aimed at the outlet, and history.
- One-time notice after an upgrade, naming the backup file.

### Changed
- Navigation is Today, Ideas, Projects, Schedule, Publications; Settings and the theme toggle moved to the sidebar footer.
- Settings now holds only preferences: appearance, project types and stage templates. Outlets moved to Publications.
- Opening a file that fails to load keeps the previously open file and shows an error.
- A recurring project's next occurrence is still created when its deadline or its "Submitted" stage is completed; the project page has a "Schedule next occurrence" button.

### Testing
- New end-to-end suite opens a generated 1.2.x file in Electron and checks the upgrade notice, the backup, data integrity, the legacy project page, and that reopening makes no second backup. The test-only `INKWELL_TEST_OPEN_DB` variable opens an existing file without resetting it.

### Data format
- Schema version 2 adds `publications`, `milestone_templates` and `projects.publication_id`. Older files are upgraded in one transaction after `VACUUM INTO` writes `<name>.pre-v2-backup-<timestamp>.inkwell` beside the original; if the backup cannot be written the file is left untouched. Projects keep the old outlet name text as well, so older readers still work, but files saved by 1.3.0 should be opened with 1.3.0 or later.

## [1.2.9] - 2026-11-25

Phase 1 of the structure redesign: safety and polish. No data-format changes.

### Added
- Every delete now asks for confirmation. Deleting a project states how many milestones and deadlines go with it.
- Always-visible "more actions" menus replace hover-only edit and delete icons on ideas, projects, deadlines and publication history.
- Dialog footers stay pinned at the bottom so Save and Cancel remain reachable on small windows; long forms scroll.
- Dashboard greeting follows the time of day.

### Fixed
- Dates now use the local calendar everywhere. Previously "today" and recurring due dates were computed in UTC, which could be a day ahead in the evening and could shift dates by one day.
- Milestone chip names are no longer cut off at 12 characters.

## [1.2.8] - 2026-11-02

### Security
- Electron 43.4.0 -> 43.8.6 (patch release on the same major; fixes advisories against 43.4.0).
- Cleared the 2 critical and 12 high audit findings: concurrently 10.0.6, vite 8.3.5, zod 4.6.7, plus transitive fixes for shell-quote, axios, follow-redirects, joi, source-map-js, @xmldom/xmldom, brace-expansion, fast-uri, js-yaml and undici.
- `keyv` 4.5.4 and `cacheable-request` 7.0.4 overrides verified intact.

### Changed
- React / React DOM 19.3.1, @hookform/resolvers 7.0.1 (zod resolver verified against zod 4), react-hook-form 7.91.0, framer-motion 14.9.0, @daypicker/react 10.0.2, @tanstack/react-query 5.105.3, drizzle-orm 0.45.4, electron-builder 26.18.1, Tailwind CSS 4.3.4, all Radix UI packages, and related UI, type, test and build tooling.
- Verified: TypeScript check, production build, and all 29 unit tests pass.

### Notes
- Remaining 21 moderate findings are one minimatch denial-of-service advisory inside electron-builder's build-time toolchain and Vitest's development tooling; they do not ship in the installed app, and npm's only suggested "fix" is a downgrade.
