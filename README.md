# github-flow-workshop

> A fork of a "Profile workshop for GitHubFlow" repository, where each workshop attendee adds one HTML profile page through a pull request.

## Overview

This repository is a fork of the workshop repository. The `upstream` remote points to the original.
The `profiles/` folder holds 55 profile pages and two template files.
The history has 57 merged pull requests. Most come from branches named `feature-<name>`.

## Objectives

The exercise practises GitHub Flow:

1. Create a feature branch, for example `feature-<name>`.
2. Copy `profiles/template.html` to a new file in `profiles/` and edit it.
3. Commit, push the branch and open a pull request.
4. Merge the pull request into `main`.

## Key Features

- One static HTML profile page per attendee in `profiles/`.
- A starting template, `profiles/template.html`.
- A merge history that shows one pull request per profile.

## Architecture

There is no application. The repository is a folder of standalone HTML files:

```text
profiles/template.html  --copy-->  profiles/<name>.html  --open-->  browser
```

There is no shared stylesheet and no JavaScript. Most pages put their CSS in a `<style>` block. No page links to another page.

## System Workflow

Each attendee follows the same path, which the merge history records:

```text
feature-<name> branch -> new profiles/<name>.html -> commit and push -> pull request -> merge into main
```

## Tech Stack

- HTML with inline CSS
- Git and GitHub pull requests
- VS Code Live Server extension (optional, for local preview)

## Quick Start

There is no build step. Open any file in `profiles/` in a browser, or use the VS Code Live Server extension.

## Configuration

| File | Setting |
| --- | --- |
| `.vscode/settings.json` | Sets the VS Code Live Server port to 5501. |
| `.env` | Holds one comment line and no settings. |

## Usage

To add a profile the same way as the attendees:

```bash
git switch -c feature-<name>
cp profiles/template.html profiles/<name>.html
# edit profiles/<name>.html
git add profiles/<name>.html
git commit -m "add <name> profile"
git push -u origin feature-<name>
```

Then open a pull request to `main` on GitHub.

`profiles/template.html` shows a 150-pixel image, an `<h1>` for the name and a `<p>` for a short introduction. Replace the Thai placeholder text with your own content.

## Project Structure

| File | Purpose |
| --- | --- |
| `profiles/template.html` | Starting page with an image, a name heading and a short text, with Thai placeholder text. |
| `profiles/template copy.html` | A second, changed copy of the template. |
| `profiles/*.html` | One static profile page for each attendee. |
| `.vscode/settings.json` | Sets the VS Code Live Server port to 5501. |
| `.env` | Holds one comment line and no settings. |
| `docs/` | Image assets for the repository. |

## Testing & Evaluation

There are no tests or checks. The repository has no CI configuration.

## Deployment

There is no deployment setup; the pages open locally in a browser.

## Monitoring & Observability

There is nothing to monitor; the pages are static files with no server code.

## Security

The pages are static HTML with no server code and no secrets. Many pages load images from external sites.

## Troubleshooting

- A profile image does not show: many profile images link to external sites, so some images may not load.
- Live Server opens on an unexpected port: the port is set to 5501 in `.vscode/settings.json`.

## Known Limitations

- This is a workshop exercise. There is no index page that links the profiles.
- The pages are static HTML. There are no tests or checks.
- Many profile images link to external sites, so some images may not load.
- The fork also has a remote feature branch with one more profile page. It is not merged into `main`.

## Contributing

This is a personal fork of a workshop repository, kept as a record of the exercise. Open an issue to report a bug or suggest a change. To join the workshop itself, open a pull request on the original repository (the `upstream` remote).

## Documentation

This README is the only documentation.

Portfolio: https://suphanut.pages.dev

## License & Ownership

This repository is a fork. The content belongs to the original workshop repository and its contributors. The repository has no licence file, so default copyright applies.

Maintained by fluke-suphanut.
