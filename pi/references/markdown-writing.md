---
type: policy
---

# Markdown authoring

For every `.md` write, check user, repository, and tool requirements first. Default to [Open Knowledge Format (OKF) v0.3](https://github.com/open-knowledge-format/open-knowledge-format/blob/main/SPEC.md) for new or substantially rewritten durable knowledge, such as decisions, runbooks, and reference notes. Keep existing project conventions and machine-facing formats, including `README.md`, `CHANGELOG.md`, `AGENTS.md`, `CLAUDE.md`, `SKILL.md`, generated files, and fixed schemas. Do not bulk-convert files or change frontmatter as part of unrelated edits. In existing OKF bundles, follow the declared version and preserve unrelated frontmatter, including unknown extension keys.

- Start each concept with `---`-delimited YAML 1.2 frontmatter and a nonempty string `type`. Add `title`, `description`, or `tags` only when useful.
- Use CommonMark with GFM tables and GitHub-style footnotes. Link to other documents with document-relative `.md` paths. Inside an existing bundle, `/path/to/file.md` may also refer to its root, not the filesystem root.
- For sourced claims, put the URL or path in `sources[].resource` and give the entry an `id` that matches the claim’s footnote label. Cite only sources used. Report only checks performed and distinguish verified facts from assumptions.
- In OKF v0.3 bundles, reserve `index.md` for grouped links and short descriptions, and `log.md` for changes grouped under `YYYY-MM-DD` headings, newest first. Prefer a root `index.md` with `okf_version: "0.3"` for new bundles. Subdirectory indexes and all logs have no frontmatter. Outside bundles, do not add indexes or logs for OKF compliance.

```markdown
---
type: reference
title: OKF concept metadata
sources:
  - id: okf-spec
    resource: https://github.com/open-knowledge-format/open-knowledge-format/blob/main/SPEC.md
---

An OKF concept requires a nonempty string `type`.[^okf-spec]

[^okf-spec]: [Open Knowledge Format specification](https://github.com/open-knowledge-format/open-knowledge-format/blob/main/SPEC.md)
```
