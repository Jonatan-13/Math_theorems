# Math theorem catalog

A project for organizing and browsing mathematical theorems by ID, alias, and topic, beginning with logic.

## Catalog source

The logic entries come from the repository owner's handwritten notes in `logic_theorems.pdf`. The source labels are LM1–LM31, including three starred variants, and L1–L259. Catalog data uses JSON, and mathematical statements use LaTeX.

## Proposed initial layout

```text
Math_theorems/
  README.md
  serve.mjs
  data/
    theorems.json
    topics.json
  public/
    index.html
    catalog.js
    styles.css
  sources/
    logic_theorems.pdf
```

Keep the theorem and topic records in `data/`, the browser files in `public/`, and the original documents in `sources/`. The local server can expose the JSON files and the source PDF at explicit URLs. A `src/` directory fits if the browser app adopts a build step or grows into several modules that need their own source layout.

## Branches and commits

Make changes on a dedicated feature branch or another appropriately named branch, such as `docs/catalog-conventions`. Merge finished branches into `main` and keep direct work off `main`.

Make atomic Conventional Commits. Each commit should cover one coherent change and use a `type(scope): summary` subject, with the scope optional. After a blank line, include a required body paragraph or bullet list specifying what changed. An example commit message follows.

```text
docs(catalog): document theorem sources

Identify the handwritten source of the logic entries and record its theorem labels.
```
