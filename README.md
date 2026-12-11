# PHP Version Shields

This repository tracks the latest PHP version and release state for every active PHP branch, and exposes that data as a JSON file that can be consumed by [shields.io](https://shields.io) dynamic JSON badges.

The workflow runs daily, so `latest.json` always reflects the current data published on [php.net](https://www.php.net/releases/branches.php).

## How it works

The [`update-versions.yml`](update-versions.yml) GitHub Actions workflow:

1. **Runs on a schedule** — daily at 06:17 UTC (and can also be triggered manually via `workflow_dispatch`).
2. **Fetches PHP release data** from `https://www.php.net/releases/branches.php` using `curl` and processes it with `jq`, producing an object keyed by branch (e.g. `php86`) with each branch's `latest` version and `state` (e.g. `active`, `security`).
3. **Compares against the existing `latest.json`** — the file is only rewritten if the version data has actually changed, with a `file_last_updated` UTC timestamp added.
4. **Commits and pushes** the updated `latest.json` using the `github-actions[bot]` identity.

## Badge usage

Add these badges to your README, replacing the branch key (`php86`) as needed:

![Latest PHP 8.6](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2FAshlaSue%2Fphp-version-shieldsio%2Frefs%2Fheads%2Fmain%2Flatest.json&query=%24.php86.latest&label=Latest%20PHP%208.6&color=777BB4)

```MD
![Latest PHP 8.6](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2FAshlaSue%2Fphp-version-shieldsio%2Frefs%2Fheads%2Fmain%2Flatest.json&query=%24.php86.latest&label=Latest%20PHP%208.6&color=777BB4)
```

![Latest PHP 8.6 State](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2FAshlaSue%2Fphp-version-shieldsio%2Frefs%2Fheads%2Fmain%2Flatest.json&query=%24.php86.state&label=Latest%20PHP%208.6%20State&color=98FB98)

```MD
![Latest PHP 8.6 State](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2FAshlaSue%2Fphp-version-shieldsio%2Frefs%2Fheads%2Fmain%2Flatest.json&query=%24.php86.state&label=Latest%20PHP%208.6%20State&color=98FB98)
```

The `query` parameter is a JSONPath expression into `latest.json` — use `$.<branch>.latest` for the version number and `$.<branch>.state` for the release state.
