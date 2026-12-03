# Math theorem catalog

A project for organizing and browsing mathematical theorems by ID, alias, and topic, beginning with logic.

## Catalog source

The logic entries come from the repository owner's handwritten notes in [logic_theorems.pdf](sources/logic_theorems.pdf). The source labels are LM1–LM31, including three starred variants, and L1–L259. Catalog data uses JSON, and mathematical statements use LaTeX.

## Project layout

```text
Math_theorems/
	README.md
	data/
		theorems/
			logic.json
		topics.json
	sources/
		logic_theorems.pdf
```

Store one theorem JSON file per major area in `data/theorems/`, beginning with [logic.json](data/theorems/logic.json). The [shared topic registry](data/topics.json) defines the hierarchy for all areas. Each theorem record has a catalog-wide unique ID and a `topicId` that points to its immediate topic. Original documents live in `sources/`.

## Indentation

Use two spaces per indentation level in JSON. In other text files, use one tab per level and set the editor's tab width to four columns. Follow the relevant language's syntax where whitespace has meaning, such as indentation-sensitive Markdown.

## Branches and commits

Make changes on a dedicated feature branch or another appropriately named branch, such as `docs/catalog-conventions`. Merge finished branches into `main` and keep direct work off `main`.

Make atomic Conventional Commits. Each commit should cover one coherent change and use a `type(scope): summary` subject, with the scope optional. After a blank line, include a required body paragraph or bullet list specifying what changed. An example commit message follows.

```text
docs(catalog): document theorem sources

Identify the handwritten source of the logic entries and record its theorem labels.
```
