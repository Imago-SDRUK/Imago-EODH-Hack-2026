Simplified website: files to copy into the repo root (Imago-EODH-Hack-2026), on the welcome-slides branch
(or a new branch from it).

1. Copy every file in this folder into the repo, keeping the slides/ subfolder (overwrite existing files).
2. Delete these two pages, which have been merged elsewhere:
     git rm overview.qmd references.qmd
3. Render:  quarto render
   (this also removes docs/overview.html and docs/references.html)
4. Commit and push.
