---
name: update-github-info
description: Keep the GitHub Info page current with concise, sourced updates.
intent: Help Mona keep the GitHub Info page current with practical developer guidance backed by recent official GitHub sources.
on:
  schedule: daily
  workflow_dispatch:
  skip-if-match: 'is:pr is:open in:body "gh-aw-workflow-id: update-github-info"'
permissions:
  contents: read
  issues: read
  pull-requests: read
strict: true
model-routing: false
engine:
  id: copilot
  copilot-sdk: true
  args: ["--allow-all-urls"]
network:
  allowed:
    - github.blog
    - github.com
    - awesome-copilot.github.com
tools:
  edit: true
  bash: [curl]
safe-outputs:
  create-pull-request:
    title-prefix: "[github-info] "
    draft: false
    max: 1
    reviewers: [mona]
    fallback-as-issue: false
    allowed-files:
      - site/content/github-info.md
---

# Update GitHub Info for Mona

Read `notes/mona-notes.md` and the current `site/content/github-info.md` before drafting.
Fetch all three sources with `curl` in the shell. Copilot's native web-fetch tool is
unavailable while its API proxy is enabled. AWF's firewall still restricts network
access to the hosts listed in `network.allowed`.

Run these commands separately:

```sh
curl --fail --location --silent --show-error https://github.blog/latest/
curl --fail --location --silent --show-error https://github.blog/changelog/
curl --fail --location --silent --show-error https://awesome-copilot.github.com/workflows/
```

Select only recent, verified information that helps developers learn GitHub faster.
Keep the page concise and practical, preserve useful existing content, and cite each
addition with a link to its specific GitHub Blog, Changelog, or Awesome Copilot
workflows source. Do not invent details or make unrelated edits. Change only
`site/content/github-info.md`.

If either required source or the target file cannot be read, report the run as
incomplete and do not propose a change. If there is no clearly useful new information
or the page needs no material update, call `noop` with a brief reason.

When the page changes, open one non-draft pull request for Mona to review using the
configured `create-pull-request` safe output. Summarize the update and cite its
sources in the pull request. Do not write directly to GitHub or modify any other file.
