# Contributing to BreezeLauncher

Thanks for your interest in contributing!

## About This Repository

**BreezeLauncherAndroid** is the release and CI hub for BreezeLauncher's Android edition. It hosts:

- CI/CD workflows (GitHub Actions)
- Release assets (downloadable APKs)
- Update manifest and changelog (`update/`)
- Issue tracking and community discussions

The application source code lives in the [BreezeLauncher](https://github.com/wisebreeze/BreezeLauncher) repository and is built here. Pull requests with source code changes should be directed there.

## How You Can Contribute

### 🐛 Report Bugs

Use the Bug Report template when opening a new issue. Include:

- BreezeLauncher version (check About / Settings)
- Android version and device model
- Minecraft (Bedrock) version you are launching
- Steps to reproduce
- Expected vs actual behavior
- Logs (if available)

### ✨ Suggest Features

Use the Feature Request template. Describe the problem you're trying to solve and your proposed solution.

### 📝 Improve Documentation

Found a typo or unclear docs? PRs to README files are welcome directly in this repo.

### 🔒 Report Security Issues

See [SECURITY.md](../SECURITY.md) — do NOT open a public issue.

## Build System

This repository uses GitHub Actions to build BreezeLauncher for Android:

- **Platform**: `arm64-v8a`
- **Min SDK**: 26 (Android 8.0)
- **Target SDK**: 37

Builds are triggered by pushes to the source repository's `main` branch and uploaded to the rolling `artifact` release. Versions are published from tagged releases (see [AGENTS.md](../AGENTS.md)).

## Commit Convention

Use [Conventional Commits](https://www.conventionalcommits.org/):

```
<type>(<scope>): <subject>
```

**Types**: `feat`, `fix`, `refactor`, `docs`, `chore`, `ci`, `build`

## Pull Request Process

1. Fork the repository
2. Create a branch: `docs/<short-desc>`, `ci/<short-desc>`, `chore/<short-desc>`
3. Write clear commit messages
4. Open a Pull Request and fill in the template
5. Respond to review feedback

### PR Checklist

- [ ] Commit messages follow Conventional Commits
- [ ] No source code changes (this repo is CI/release only — source PRs go to BreezeLauncher)
- [ ] CI workflow changes tested (if applicable)

## Questions?

Open an issue with the `question` label, or start a Discussion.
