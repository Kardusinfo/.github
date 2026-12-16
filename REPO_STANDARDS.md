# Kardusinfo Repository Standards

## 1. Repository Naming (`kebab-case`)

All GitHub repositories use lowercase `kebab-case` with the pattern `<product-or-client>-<surface>`:

| Surface | Suffix | Example |
| :--- | :--- | :--- |
| Backend / Core API | `-core` or `-api` | `korpri-run-2026-core`, `topkarir-global-core` |
| Web Frontend | `-web` or `-app` | `korpri-run-2026-web`, `topkarir-global-app` |
| Mobile App (Flutter) | `-mobile` | `korpri-run-2026-mobile`, `sitea-mobile` |
| Admin / Dashboard | `-admin` | `korpri-run-2026-admin` |
| Brand / Design System | `-brand-system` | `kardusinfo-brand-system` |
| Architecture / Docs | `-blueprint` | `topkarir-blueprint` |

> **Note for Flutter/Dart:** Keep `name:` in `pubspec.yaml` and `.dart` filenames in `snake_case` per [Effective Dart](https://dart.dev/effective-dart/style), while keeping the GitHub repository name in `kebab-case`.

## 2. README Template

```markdown
# <Project Name>

Short, concrete description of what this repository builds and who it serves.

## Stack

- **Framework:** ...
- **Database / Storage:** ...
- **Deployment:** ...

## Local Setup

```bash
# install & run commands
```
```
