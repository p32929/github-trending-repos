# Changelog

What changed in Github Trending Repos, newest first. The project has no version numbers or releases yet, so changes are grouped by month.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## 2026-11

### Changed

- Docs: README rewritten in plain English, with a new share and support footer and a "You might also like" row of other apps.

## 2026-09

### Added

- Docs: a Sponsor button (Buy Me a Coffee) in the README.

## 2025-05

### Fixed

- A repo trending in several languages is shown only once.
- The repo link in the README.

## 2024-11

### Added

- Trending lists are fetched by a scraper that sends results to the page live over Socket.IO, as each language finishes.
- More languages.

### Changed

- All languages load at the same time every time.
- The page connects right away and shows loading states while lists arrive.
- A smaller progress bar.

### Removed

- The saved trending data that used to ship with the repo.

## 2024-10

### Added

- A button to fetch the lists again on demand.
- The date of the last fetch is saved and shown.
- More languages and a GitHub icon.

### Changed

- Fetching waits to finish, tries twice and waits longer between retries before it shows an error.

### Fixed

- Layout fixes.

## 2024-09

### Added

- First version: GitHub's daily trending repositories for many languages in one sortable table.
- Force a fresh fetch of the trending lists.
