# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repository is

This is **awesome-nodejs** — a curated "Awesome" list of Node.js packages, tools, and
resources maintained by Sindre Sorhus (shorthand URL: [node.cool](https://node.cool)).
It is **not a software project**: there is no `package.json`, no source code, no build
step, and no test suite. The deliverable is a single Markdown file, `readme.md`, plus its
supporting contribution docs.

Almost every change is an edit to `readme.md`: adding, removing, or re-describing a package
link. Validation is entirely human (maintainer PR review) — there is no CI or linter.

## Key files

- `readme.md` — the curated list itself (the only content file that normally changes)
- `contributing.md` — the rules every entry must follow (read before editing `readme.md`)
- `.editorconfig` — tabs, LF line endings, UTF-8, trim trailing whitespace, final newline
- `.gitattributes` — forces `eol=lf` on all files
- `.github/pull_request_template.md` — the PR promise contributors must affirm

## Formatting rules for list entries

Entries must use this exact format, and these conventions are enforced in review:

```
[package](https://github.com/owner/repo) - Description.
```

- Link to the **GitHub repo**, not npmjs.com or a marketing website.
- Add new entries to the **bottom of the relevant category**.
- Description: short, descriptive, **not** a marketing tagline, **not** title-case.
- Start with a capital letter, end with a full stop. Do **not** start with `A`/`An`.
- Do **not** mention "Node.js" in the description — it is implied.
- One suggestion per pull request.

## Quality bar for new entries (from contributing.md)

- Project should be **30+ days old** and have **100+ GitHub stars**.
- No boilerplates; no SDKs/deploy tools for SaaS products.
- Must be broadly useful (niche items belong only in the "Mad science" category).
- If similar to an existing entry, the PR must argue why it is better.

## Editing conventions

- Match `.editorconfig`: indent with **tabs**, keep **LF** line endings, no trailing
  whitespace, end the file with a single newline.
- The document order (Official → Packages with ~40 subcategories → Package Manager →
  Resources → Related lists) is intentional; preserve it. Keep the table of contents in
  sync with any section changes.
