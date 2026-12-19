---
created: 2026-06-13T19:23
"modified: ": 2026-06-13T19:44
---
# File Naming Rules

Rules in `/rules` are ground documents for this Obsidian vault. When making changes in this vault, follow these rules. If a requested change conflicts with a rule, challenge the request and clarify before changing the vault.

Filesystem names must always be lowercase, contain no spaces, and use hyphens to separate words for human clarity.

This rule applies to file and directory names only. It does not apply to Markdown headings, note titles, aliases, tags, MOC names, or other frontmatter values. Those values may use normal capitalization, spaces, and punctuation.

Examples of valid filenames:

```text
moc/linux.md
moc/compute-infrastructure.md
notes/linux-systemd-timers.md
references/linux-kernel-documentation.md
journal/2026-06-15.md
```

Examples of valid frontmatter values inside those files:

```yaml
title: "Linux systemd timers"
aliases:
  - "systemd timers"
primary_moc: linux
```

For top-level MOCs, prefer plain human-topic slugs such as `moc/linux.md` or `moc/compute-infrastructure.md`. A note is named `<slug>.md` from its title, with no classification prefix, and is filed by its `primary_moc`.

Exceptions: `README.md`, `AGENTS.md`, and `RUNBOOK.md` may use uppercase names because they are conventional top-level documentation files.
