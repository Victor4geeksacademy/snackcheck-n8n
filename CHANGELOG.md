# Changelog

This project follows [Semantic Versioning](https://semver.org).

## [1.0.0] - 2026-12-29
### Added
- `POST /nutrition-check` webhook with usage instructions for empty requests.
- Barcode validation (400) and Open Food Facts lookup with not-found (404), insufficient-data (200) and source-unavailable (503) answers.
- Traffic-light labels, concern score, Nutri-Score reading and worst-of-two verdict level.
- Two AI prompts chosen by level, with a fixed sentence if the AI fails.
- Plain-text verdict with headline, key numbers and markers.
- Diagram, README and test log.
