# Changelog

## 1.0.6 - 2026-12-18

- Development and build dependencies moved to fixed releases: `glob` 14.0.9 (CVE-2026-137196), `minimatch` 11.0.18 (CVE-2026-140006, CVE-2026-140007, CVE-2026-140008).
- CI and release builds run on the Node.js 24.24.0 security release (Node.js 22 and 26 lanes moved to 22.24.0 and 26.15.1 where tested).
- `npm audit` of the development install reports 0 vulnerabilities (previously 2).

## 1.0.5 - 2026-11-04

- Upgrade glob to 14.0.3 and adopt the published load-plugin security update, preserving the callback API. Refresh the remaining Stackline dependencies and validate the published README.

## 1.0.2 - 2026-09-28

- Replace stale direct runtime and development dependencies with verified Stackline maintenance forks, preserving existing import names and compatibility tests.

## 1.0.1 (2026-09-28)

- Standardize package documentation, preserve the API reference and upstream attribution, and add Stackline community links.
- Add focused npm discovery keywords and consistent repository metadata.
- Keep runtime behavior and dependency versions unchanged.
- Correct the pinned artifact-upload action commit while preserving the publish.yml workflow and Prod environment.

## 1.0.0

- Fork unified-engine 10.1.0 under @stackline with its MIT license, callback API and unified 10 / vfile 5 type model.
- Replace glob 8 with glob 13 and bridge the Promise result into the existing callback flow; explicitly preserve brace expansion detection.
- Use @stackline/load-plugin to remove deprecated glob dependencies from plugin resolution.
- Preserve exact public declaration files from the verified upstream npm release; validate consumer types with current TypeScript.
- Add brace, extglob, multi-pattern, unmatched, directory, ignore and single-file regression coverage; retain upstream integration suites.
