# Versioned API documentation plugin

Status: draft. Scope: [#452](https://github.com/xidl/xidl/issues/452).

## Goal and ownership

Generate a complete, deterministic documentation site from the compiler's
projected contracts. Install the renderer separately as `xidl-docs`; invoke it
with `xidlc gen -o generated/docs docs billing.idl`.

The compiler owns parsing, import resolution, version selection, HTTP mapping,
wire names, and version-map facts. The plugin owns publication selection,
documentation links, change review, Markdown, HTML, and AI indexes. A renderer
must never reinterpret HTTP annotations or infer business migrations.

## Primitives, from project to page

| Primitive | Responsibility | Composition and stability |
| --- | --- | --- |
| Project input | Supply all compilation units in one generation request | Opt-in generator property; reusable by any whole-project generator |
| Contract projection | Supply each selected version and existing semantic input | Reuses HIR and version-map; no second parser or lifecycle interpreter |
| Published page | One identity, version, title, Markdown body and references | Shared source for HTML, Markdown, navigation and AI output |
| Change fact | Added, Removed or Changed with old/new contract evidence | Separate from compatibility assessment and author prose |
| Release note | Author-supplied explanation and explicit review | Joins a unit and adjacent version pair; never invents migrations |
| Site assembly | Resolve links and emit a deterministic artifact set | One final assembly per project; rejects duplicate page identities |

These boundaries are composable, general-purpose, orthogonal and stable. The
project input contains no site framework. A page contains no compiler workflow.
Change facts contain no business claims. Site adapters consume published pages.
No event bus is needed for a synchronous build: explicit input and output
artifacts provide the composition boundary without hidden lifecycle state.

## Compiler integration

Add an opt-in `generation_scope = "project"` property and a versioned `Project`
semantic input to the existing NDJSON generator protocol. The driver resolves
the complete import graph first and reuses the existing HIR generator for every
unit. It sends the complete bundle to the external generator once, then writes
its file artifacts. Existing generators keep their unit-scoped behavior.

Each project unit has a logical identity, imports, version-map facts and typed
per-version projections. Machine paths and declaration IDs are not page IDs.
Unsupported project formats and unsupported transport projections fail clearly.

## Documentation pipeline

1. Read project and publication configuration.
2. Consume existing HTTP projections and reuse the OpenAPI schema/operation
   adapter for effective wire shapes; retain HIR and version-map alongside it.
3. Build stable operation and type pages, with field anchors and shared links.
4. Join adjacent version facts with published operation reference ranges.
5. Attach author Markdown and report missing review/upgrade information.
6. Render each page to Markdown and HTML, and build grouped AI indexes from
   the same published page collection.

The first transport adapter is HTTP. Non-HTTP contracts must receive an explicit
unsupported-transport error rather than HTTP-looking documentation.

## Publication and determinism

Configuration supplies deployment URL, title, operation/type exclusions,
release notes and full-index limits. Only the selected public dependency
closure enters output. Excluded declarations referenced by published APIs are
reported instead of silently leaking private definitions.

Pages use logical unit, version and declaration names. Assembly uses sorted
collections, validates references and rejects path collisions. No timestamps,
absolute source paths or arbitrary traversal order enter published content.
`llms-full.txt` either contains every published Markdown page or generation
fails when its configured byte limit is exceeded.

## Change review

Machine facts, compatibility judgement and author prose are displayed
separately. Compatibility defaults to `Needs review` whenever transport direction
or meaning is not established. Deprecated declarations remain referenceable.
Documentation-only edits are not wire changes. Removed and added fields are not
paired as renames without evidence. Strict publication validation rejects
unreviewed changes and missing author impact or upgrade explanations.

## Validation

Per the requested workflow, implementation adds no test source. After feature
completion, validate real CLI generation for the billing example, shared types,
imports and multiple roots, lifecycle isolation, exclusions, release notes,
strict validation, deterministic rebuilds and malformed input. Inspect HTML and
Markdown links and full-index completeness. Run existing repository checks and
report environment or baseline failures separately. Two read-only reviewers
inspect real business compositions after implementation; the primary agent
verifies findings and owns all edits.

## References

- [Issue #452](https://github.com/xidl/xidl/issues/452)
- [Plugin contract](../../xidlc/src/jsonrpc/ipc.idl)
- [Version-map model](../../xidl-parser/src/versioning/map/model.rs)
- [HTTP projection](../../xidl-parser/src/rest_hir/model/document.rs)
- [llms.txt proposal](https://llmstxt.org/)
- [CommonMark renderer](https://docs.rs/pulldown-cmark/)
