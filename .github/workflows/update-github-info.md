---
name: update-github-info
description: Draft website updates for Mona's GitHub Info site from official GitHub sources.
intent: Keep Mona's GitHub Info website current with concise, practical updates supported by official GitHub sources.
on:
  workflow_dispatch:
  schedule:
    - cron: '17 9 * * *'
permissions:
  contents: read
  pull-requests: read
strict: true
network:
  allowed:
    - github.com
    - github.blog
    - awesome-copilot.github.com
tools:
  edit:
  web-fetch:
engine:
  id: copilot
  copilot-sdk: true
safe-outputs:
  create-pull-request:
    title-prefix: "[mona] "
    draft: true
    fallback-as-issue: false
    allowed-files:
      - "site/content/github-info.md"
---

# Update Mona's GitHub Info website

Read `notes/mona-notes.md` before making any changes.

Use these sources:
- Mona's notes: `notes/mona-notes.md`
- GitHub Blog: https://github.blog/latest/
- GitHub Changelog: https://github.blog/changelog/
- Awesome Copilot workflows: https://awesome-copilot.github.com/workflows/

Web fetch https://awesome-copilot.github.com/workflows/ and fetch the existing public
sources. Review the current content in
`site/content/github-info.md`, and update it with concise, practical GitHub
guidance. Preserve Mona's editorial style and source-attribution requirements:
mention the GitHub Blog or GitHub Changelog whenever a change comes from that
source.

Open a pull request for Mona to review. Use a pull request title that mentions
Mona or GitHub Info. Keep the change focused on
`site/content/github-info.md`. Do not write directly to `main`; rely on
`safe-outputs` with `create-pull-request`.

If the fetched sources do not provide a substantive, correctly sourced update,
call `noop` with a brief reason and do not create a pull request.
