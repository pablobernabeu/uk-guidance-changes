# Changelog

All notable changes to UK Guidance Changes are recorded in this file. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and the project uses [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.3.0] - 2026-12-26

### Changed

- The project is now called UK Guidance Changes, so that its name describes it. It was called What It Said before. The repository and the site have new addresses, and the old ones lead to them. The feeds have new addresses too, so readers of feeds need to subscribe again.
- The titles of the pages say that they hold changes of wording, and the data page describes the record as a dataset for search engines. Pages on which no change has been found stay out of search engines until one is.
- Headings and links name their subject in plain words, and the picture for shared links is drawn again.
- The pages and documents no longer say that a person will check the labels, the list of pages or the changes that are held back, since no such check is planned. They say instead that no person has checked them.
- The site and the documents say that the daily check runs once a day. They used to say that it runs in the morning, but GitHub starts it between late morning and early afternoon.

### Added

- A job in the workflow runs the type check and the unit tests on Node 22.18.0, the minimum that `package.json`, the README and the contributing guide state, which no job tested before. Node 22.18.0 lets a suite that fails while it is being built pass without counting it, so the job also fails on any test or suite that its report marks as failed.

## [0.2.1] - 2026-12-21

### Changed

- The site no longer keeps a chosen theme after the visit. The choice now holds only in the tab where it was made, until that tab is closed. Before a visitor chooses, the site stores nothing in the browser. A choice kept by an earlier version is removed at the next visit, and the theme then follows the system until the visitor chooses again.
- The About page links to StillSays, the sister project whose engine the rules for labels use, now that its site is public.

## [0.2.0] - 2026-12-20

### Added

- A blind check of the label sample: `node scripts/blind-check.ts` writes a page on which a person answers the reader's question for each of the 100 passages, by keyboard and without seeing what the rules or the model reader said, and `node scripts/blind-score.ts` compares the answers with both, in the measures of `docs/LABELS.md`.

### Changed

- The site no longer implies that an edit was published as minor when GOV.UK's date of the last major update stood still, since on guides that date does not always move when a note is added. Each change now quotes the notes of GOV.UK's change history that are dated between its two readings, and the daily capture keeps each page's whole change history in `data/pages/<page>/notes.json`.

## [0.1.0] - 2026-12-18

The first public release.

### Added

- A daily capture of 330 GOV.UK guidance pages in eight topics from the GOV.UK Content API, which stores a new version only when the text or a link changes and writes a log for every day.
- A comparison of each new wording with the one before, which pairs edited passages, shows a passage that moved once, as moved, and leaves out paragraphs that were only split in another way.
- Labels for each changed passage (amount, date or period, duty or option, condition, negation, contact details, link and wording), given by rules built on the StillSays engine 0.2.0, with a check against a random sample of 100 passages in `docs/LABELS.md`.
- A record of GOV.UK's date of the last major update and of the page's own list of changes beside each change, and of the kinds of page that show that date to readers.
- Earlier wordings for 121 pages from copies that Common Crawl made since October 2025, dated as intervals and kept apart from the daily changes.
- Changes held back for a person to release or discard when one run finds too many at once.
- A static site with the latest changes, a page for every GOV.UK page, the full text of every recorded wording under an address that will not change, a date finder, topic and weekly pages, Atom feeds, search, and pages on the methods and the project.
- Downloads of the changes as CSV and JSON and of a list of the recorded wordings as CSV, with the label sample.
- GitHub issues that open when the capture or the build fails, or when many pages cannot be read, and close after the next good run.

[Unreleased]: https://github.com/pablobernabeu/uk-guidance-changes/compare/v0.3.0...HEAD
[0.3.0]: https://github.com/pablobernabeu/uk-guidance-changes/compare/v0.2.1...v0.3.0
[0.2.1]: https://github.com/pablobernabeu/uk-guidance-changes/compare/v0.2.0...v0.2.1
[0.2.0]: https://github.com/pablobernabeu/uk-guidance-changes/compare/v0.1.0...v0.2.0
[0.1.0]: https://github.com/pablobernabeu/uk-guidance-changes/releases/tag/v0.1.0
