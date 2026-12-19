---
title: "Human Maintenance of this Knowledge Base"
aliases:
  - "human maintenance of this knowledge base"
  - "maintaining the knowledge base without ai"
type: note
primary_moc: how-to-use-this-knowledge-base
related_mocs: []
tags:
  - knowledge-base
  - maintenance
  - workflow
created: 2026-06-15
updated: 2026-06-19
---

# Human Maintenance of this Knowledge Base

If AI tools became unavailable, this vault should remain maintainable through a small repeatable human workflow and a few simple scripts. The goal is to remove judgment from everything except the actual filing choice: which MOC a note belongs under.

## Core Workflow

Use this process every time a rough note becomes durable:

1. Capture the rough note in `journal/YYYY-MM-DD.md` or another temporary capture note.
2. Decide whether it belongs in `notes/`, `moc/`, `references/`, or `runbooks/`.
3. Pick the most specific MOC the note belongs under; its slug becomes the note's `primary_moc`.
4. Create the note from the appropriate template, named `<slug>.md` from its title.
5. Add frontmatter: `title`, `primary_moc`, any `related_mocs`, and optional tags.
6. Link the note from its primary MOC.
7. If no suitable MOC exists, create one.
8. Periodically review temporary capture notes and cleanup queues.

## Helpful Scripts

A full vault can provide small scripts under `scripts/`:

```text
scripts/new-note.sh
scripts/new-moc.sh
scripts/check-vault.sh
scripts/list-unlinked-notes.sh
scripts/triage-uncategorized.sh
```

These scripts are workflow examples and are not included in this reduced public repository.

`new-note.sh` should prompt for title, primary MOC, and tags, then create a lowercase hyphenated file in `notes/` from `templates/note-template.md`.

`new-moc.sh` should prompt for title, parent MOC (blank for a top-level MOC), related MOCs, and tags, then create a lowercase hyphenated file in `moc/`.

If a MOC is marked top-level, the script should print a reminder to consider adding it manually to `home.md`. It should not edit `home.md` automatically because top-level status is a human navigation judgment.

## Validation

If implemented, `scripts/check-vault.sh` should check that:

- filenames are lowercase
- filenames contain no spaces
- required directories exist
- required templates exist
- notes have frontmatter
- notes have `title`
- notes have `type`
- notes in `notes/` have `primary_moc`
- MOCs have `type: moc`
- no new content is added to legacy inbox placeholders

Run it before commits:

```bash
bash scripts/check-vault.sh
```

## Weekly Review

Once a week:

1. Open `home.md`.
2. Check whether top-level MOCs still feel right.
3. Open `moc/how-to-use-this-knowledge-base.md`.
4. Review temporary capture notes.
5. Promote useful journal entries.
6. Link orphaned notes into MOCs.
7. Archive dead material.

## Standard

Do not try to file everything perfectly. The goal is:

```text
Good enough to find again.
Good enough to group with nearby notes.
Good enough for a future human to understand why it is there.
```

The system works if note creation is easy, filing is by MOC, and MOCs stay curated.
