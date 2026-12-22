# create-oxleaf

The installer behind `npm create oxleaf`: it downloads a starter of
[oxleaf/starter](https://github.com/oxleaf/starter), checks it against `starters.json` and sets up
the site. Write code, comments and docs in English.

- **Source:** the installer and its starters are built in
  [oxleaf/cms](https://github.com/oxleaf/cms) (`packages/create-oxleaf` and `fixtures/starter`) and
  exported to this repository with each release. Open a pull request with a change to the installer
  there. This repository holds the workflows that test and publish the export.
- **Scope:** bug fixes and performance work are welcome. A new feature needs an issue labelled
  `kind/feature` and `status/accepted` first; other feature pull requests are closed.
- **Release:** `package.json`, `starters.json` and the tag `v<version>` hold one version. The
  release of `oxleaf/starter` with the same tag goes out first, because `release.yml` downloads its
  archives and compares their checksums before it publishes to npm.
- **Skills:** `.agents/skills/<name>/` holds the skills, pinned in `skills-lock.json`, and
  `.claude/skills/<name>` links each one for Claude Code. Follow `git-conventions` for branches,
  commits and pull requests.

## Checks

```sh
npm ci --ignore-scripts
npm test
npm pack --dry-run
```
