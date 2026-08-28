# CLAUDE.md — Awesome Claude Skills

A curated "awesome list" of Claude Skills. Fork of the Composio-maintained list. **`README.md`
is the product** — it is the index people actually read, and the skill directories exist to be
linked from it. A skill added without a README entry is invisible.

## Two tiers, different bars, don't mix them

| Tier | Where | Count | What it is |
|---|---|---|---|
| Curated | root-level directories | 30 | hand-written skills, each meeting the `CONTRIBUTING.md` bar |
| Generated | `composio-skills/` | 832 | auto-generated Composio/Rube MCP automation wrappers, one per SaaS toolkit |

The curated tier is judged against `CONTRIBUTING.md`: solves a real problem from actual usage
(not hypothetical), documented with examples, tested on Claude.ai / Claude Code / API, safe
(confirms before destructive operations), portable. The generated tier is bulk output with a
uniform shape — a frontmatter `requires: mcp: [rube]`, a toolkit link, and "always search
tools first for current schemas."

**Hold new hand-written skills to the curated bar, and don't hand-edit generated ones** — an
edit inside `composio-skills/` is lost the next time that tier is regenerated, and it makes
832 uniform files stop being uniform.

## Known drift in this fork — read before trusting the README

The most recent commit here moved the Composio skills into `composio-skills/` and restored the
original curated skills at root. The README was not updated to match, and the two tiers are not
the same set of skills. Concretely, as of now:

- **78 of the 103 root-relative directory links in `README.md` are dead.** The whole
  "App Automation via Composio" section links `./close-automation/`, `./hubspot-automation/`,
  `./jira-automation/` and 75 more.
- Those 78 directories **do not exist anywhere in the repo** — not at root, not under
  `composio-skills/`. They were not moved; they were replaced by a differently-named,
  differently-generated set.
- The README still says "78 SaaS apps". `composio-skills/` holds **832** directories.

So: **verify a path before citing it from the README**, and treat the "78 apps" line and every
link in that section as stale rather than as evidence a skill exists. Fixing this is real work
(reconcile the section against `composio-skills/`, or restore the 78) and is worth doing
deliberately, not as a drive-by edit inside another change.

## Skill structure

```
skill-name/
└── SKILL.md          lowercase-with-hyphens directory name; frontmatter name matches it
```

```yaml
---
name: skill-name
description: One sentence — what it does and when to use it.
---
```

Then: what it helps accomplish, **When to Use This Skill**, Instructions, Examples. A skill may
carry supporting files alongside `SKILL.md` (`theme-factory/` ships `themes/` and a PDF), but
`SKILL.md` is what makes it a skill.

`template-skill/` is the starting point for a new one.

## Adding a skill

1. Create the directory at root, lowercase-with-hyphens.
2. Write `SKILL.md` to the `CONTRIBUTING.md` template.
3. **Add it to `README.md` under the right category heading** — Document Processing,
   Development & Code Tools, Data & Analysis, Business & Marketing, Communication & Writing,
   Creative & Media, Productivity & Organization, Collaboration & Project Management,
   Security & Systems. Same change, not a follow-up.
4. Attribute the original source or person where the use case came from.

## Sharp edges

- **`composio-skills/` has 832 subdirectories and the repo has ~1,141 files total.** A recursive
  glob or content search across the repo is dominated by generated boilerplate that all looks
  alike. Scope searches to root directories, or to `composio-skills/` specifically, rather than
  sweeping `**/SKILL.md` and reading the result.
- Descriptions drive auto-discovery. A vague `description` is the single most common reason a
  skill never triggers — write it as *when to use this*, not *what this is*.
- Root holds a few things that are not skills — `connect`, `connect-apps`,
  `connect-apps-plugin`, `skill-share`, `document-skills`. Check for `SKILL.md` before assuming
  a root directory is a skill.
- This is a fork. Curation changes generally belong upstream; check before diverging further,
  since the fork is already carrying one unreconciled reorganization.
