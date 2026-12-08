---
name: update-github-info
description: Refreshes site/content/github-info.md from the latest GitHub Blog and Changelog and opens a pull request for Mona to review.
on:
  #schedule: daily 08-12-27: COMMENTED BECAUSE WORKFLOW UNABLE TO CALL AGENT TO EXECUTE IT!!! 
  workflow_dispatch:
permissions:
  contents: read
engine:
  id: copilot
  copilot-sdk: true
tools:
  edit:
  web-fetch:
network:
  allowed:
    - defaults
    - github.blog
    - github.com
    - awesome-copilot.github.com
safe-outputs:
  create-pull-request:
    title-prefix: "[update-github-info] "
    labels: [automation]
    reviewers: [mona]
    allowed-files:
      - site/content/github-info.md
    if-no-changes: ignore
  noop:
---

# Update GitHub Info

Keep `site/content/github-info.md` current with the latest GitHub news and open a pull request for Mona to review.

## Steps

1. Read `notes/mona-notes.md` and follow its guidance on tone, structure, and focus.
2. Use web fetch to read https://github.blog/latest/ for the most recent GitHub Blog posts.
3. Use web fetch to read https://github.blog/changelog/ for the most recent changelog entries.
4. Use web fetch to read https://awesome-copilot.github.com/workflows/ for the Awesome Copilot workflows.
5. Update `site/content/github-info.md` with the relevant new information, preserving its existing structure and front matter. Link each item to its source URL and do not invent details that are not on those pages.
6. Edit only `site/content/github-info.md`. Never write directly to `main`.
7. Open a pull request with a short summary of what changed so Mona can review it.

If the fetched content leads to no meaningful change to the file, call `noop` instead of opening a pull request.
