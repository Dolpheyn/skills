# AGENTS.md

Layout and rules for this repo. Modeled on mattpocock/skills.

## Layout

Skills live in bucket folders under `skills/`:

- `productivity/`: general workflow tools, not code-specific
- `engineering/`: daily code work (none yet)
- `misc/`: kept around but rarely used, not promoted
- `in-progress/`: beta, not shipped in the plugin
- `deprecated/`: retired

Every skill in `productivity/` or `engineering/` (the **promoted** buckets) must have a reference in the top-level `README.md` and an entry in `.claude-plugin/plugin.json`'s `skills` array. The plugin ships exactly the promoted set. Skills in `misc/`, `in-progress/` and `deprecated/` must not appear in either.

Each bucket folder has a `README.md` that lists every skill in it with a one-line description, the skill name linked to its `SKILL.md`. Promoted buckets group entries into **User-invoked** and **Model-invoked**; non-promoted buckets use a flat list.

## Invocation

Every `SKILL.md` is one of two kinds. See `.agents/invocation.md` in mattpocock/skills for the long version; the short one:

- **User-invoked**: only reachable when the human types its name. Set `disable-model-invocation: true` in the frontmatter and `policy.allow_implicit_invocation: false` in `agents/openai.yaml`. The `description` is human-facing: one line, no trigger lists.
- **Model-invoked**: reachable by model or user. Omit `disable-model-invocation` and the `policy` block. The `description` keeps trigger phrasing ("Use when...") so auto-invocation fires.

Every skill carries an `agents/openai.yaml` beside its `SKILL.md` with `interface.display_name` and `interface.short_description`. Keep it in sync with the frontmatter.

## Checks

`npm run check-frontmatter` parses every `SKILL.md` frontmatter with the `yaml` package, the same parser the `skills` installer uses. CI runs it on every push and PR. Quote any frontmatter value containing `: ` or starting with a YAML indicator character.

Every skill entry in the top-level `README.md` links the skill name to its `SKILL.md`.

## Prose

No em-dashes in this repo's prose (`SKILL.md` files, docs, `README.md`, `AGENTS.md`, code comments). Where a sentence reaches for one, rewrite it with a comma, colon, period, parentheses, or a conjunction. Quotes of source material keep theirs.

This repo is written in its own style: if you edit anything here, follow the `icc-talk` skill.
