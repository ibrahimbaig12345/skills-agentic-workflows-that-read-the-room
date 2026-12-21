---
name: update-github-info
description: Keep the GitHub Info page current with practical, sourced updates.
intent: Keep GitHub Info useful and current for developers learning GitHub.
on:
  schedule: daily
  workflow_dispatch:
  skip-if-match: 'is:pr is:open in:title "[GitHub Info]"'
permissions:
  contents: read
  pull-requests: read
strict: true
engine:
  id: copilot
  copilot-sdk: true
network:
  allowed: [copilot, github.blog, github.com]
tools:
  edit: true
  web-fetch: {}
safe-outputs:
  create-pull-request:
    title-prefix: "[GitHub Info] "
    reviewers: [mona]
    allowed-files:
      - site/content/github-info.md
    max: 1
    draft: false
---

# Update GitHub Info

Read `notes/mona-notes.md` and the current `site/content/github-info.md` before
making any changes. Fetch both `https://github.blog/latest/` and
`https://github.blog/changelog/` for current, official source material.

Select only noteworthy updates that help developers learn GitHub faster and
fit the page's existing themes. Keep additions short and practical. Verify each
detail against the fetched source, and include a link to the relevant GitHub
Blog or Changelog item whenever an update comes from either source. Do not
invent details, repeat existing content, or make speculative edits.

Edit only `site/content/github-info.md`. If there is no useful, sufficiently
verified change, make no edits and call `noop` with a brief reason. Otherwise,
open one pull request for Mona to review, summarizing the changes and linking
their sources. Do not merge the pull request or publish the changes.
