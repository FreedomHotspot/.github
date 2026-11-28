# FreedomHotspot/.github

**Status:** active

This is the public **org-level [`.github`](https://docs.github.com/en/communities/setting-up-your-project-for-healthy-contributions/customizing-your-organizations-profile) repository** for the [FreedomHotspot](https://github.com/FreedomHotspot) GitHub organisation. It exists for one reason: GitHub renders [`profile/README.md`](profile/README.md) on the **public org page** at [github.com/FreedomHotspot](https://github.com/FreedomHotspot).

If you're looking for the FreedomHotspot product, that's at [freedomhotspot.com](https://www.freedomhotspot.com); to sign in, [wifimanagementportal.com](https://wifimanagementportal.com).

## What's in here

| Path | Purpose |
|---|---|
| [`profile/README.md`](profile/README.md) | The content rendered on [github.com/FreedomHotspot](https://github.com/FreedomHotspot). Updated when the public-facing org pitch changes. |
| [`.github/pull_request_template.md`](.github/pull_request_template.md) | The default pull request description for every repository in the organisation that has no template of its own. |
| `README.md` (this file) | Explains the repo to anyone who clicks through to it. |

## Sister repo

Contributor guidance for our **private** repositories, such as `CONTRIBUTING.md`, lives in a separate, **private** `.github-private` repository. This split keeps the public profile in this repository minimal and out of view of contributor templates that aren't relevant to outside readers.

## Editing the public profile

1. Open a pull request against `main` modifying `profile/README.md`.
2. Once merged, the rendered content updates on the org page within a few minutes.

## Related repos

| Repo | Relationship |
| --- | --- |
| [`.github-private`](https://github.com/FreedomHotspot/.github-private) | The same idea for private repos — CONTRIBUTING, PR template |

## What this does not do

- **No community-health defaults beyond the pull request template.** GitHub
  applies default community health files only from this public repository,
  to every repository in the organisation that has no file of its own.
- **No code, no CI, no release process.** It exists to render one Markdown file
  on the org page.
