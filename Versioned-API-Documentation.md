# Versioned API documentation plugin

Status: draft. Scope: [#452](https://github.com/xidl/xidl/issues/452).

## Goal and ownership

Generate a complete, deterministic documentation site from the compiler's
projected contracts. Install the renderer separately as `xidl-http-docs`; invoke
it with `xidlc gen -o generated/docs http-docs path/to/xidl.toml`. The public
target is `http-docs` because its adapter documents HTTP APIs, including
webhooks.

The compiler owns parsing, import resolution, version selection, HTTP mapping,
wire names, and version-map facts. The plugin owns publication selection,
documentation links, change review, Markdown, HTML, and AI indexes. A renderer
must never reinterpret HTTP annotations or infer business migrations.

## Primitives, from project to page

| Primitive           | Responsibility                                             | Composition and stability                                             |
| ------------------- | ---------------------------------------------------------- | --------------------------------------------------------------------- |
| Project input       | Supply all compilation units in one generation request     | Opt-in generator property; reusable by any whole-project generator    |
| Contract projection | Supply each selected version and existing semantic input   | Reuses HIR and version-map; no second parser or lifecycle interpreter |
| Published page      | One identity, version, title, Markdown body and references | Shared source for HTML, Markdown, navigation and AI output            |
| Change fact         | Added, Removed or Changed with old/new contract evidence   | Separate from compatibility assessment and author prose               |
| Release note        | Author-supplied explanation and explicit review            | Joins a unit and adjacent version pair; never invents migrations      |
| Site assembly       | Resolve links and emit a deterministic artifact set        | One final assembly per project; rejects duplicate page identities     |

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

Rust consumers with exhaustive matches on the public `CodegenInput` enum must
handle its new `Project` variant. The opt-in stdio behavior does not remove this
source-level API change; compiler and plugin versions must match.

The existing library loader expands the manifest's `files`, `exclude` and
dependency mounts before this project boundary. All selected API roots and their
imports enter one request and one website, sharing the overview, references,
navigation, search and AI indexes. A manifest directory or several explicit IDL
inputs use the same path. No per-file website or site-merging phase is needed.
The manifest owns the input set; `xidl-http-docs.toml` owns publication
settings. These remain separate responsibilities rather than adding HTTP fields
to the language's library manifest.

The runnable [manifest example](https://github.com/xidl/xidl/blob/feat/versioned-api-docs/examples/documentation/xidl.toml) contains
billing and payments API roots. Payments imports the billing v2 payment model;
the single site retains billing's v1/v2 comparison and shared model references.

Each project unit has a logical identity, explicit-root ownership, import
timeline metadata, version-map facts and typed per-version projections. Machine
paths and declaration IDs are not page IDs. Unsupported project formats and
unsupported transport projections fail clearly.

## Documentation pipeline

1. Read project and publication configuration.
2. Consume existing HTTP projections and reuse the OpenAPI schema/operation
   adapter for effective wire shapes; retain HIR and version-map alongside it.
3. Build stable operation and type pages, with field anchors and shared links.
4. Join adjacent version facts with published operation reference ranges.
5. Attach author Markdown and report missing review/upgrade information.
6. Render each page to Markdown and HTML, and build grouped AI indexes from the
   same published page collection.

The first transport adapter is HTTP. Non-HTTP contracts must receive an explicit
unsupported-transport error rather than HTTP-looking documentation.

## Publication and determinism

Configuration supplies deployment URL, title, operation/type exclusions, release
notes and full-index limits. Only the selected public dependency closure enters
output. Excluded declarations referenced by published APIs are reported instead
of silently leaking private definitions.

Pages use logical unit, version and declaration names. Assembly uses sorted
collections, validates references and rejects path collisions. No timestamps,
absolute source paths or arbitrary traversal order enter published content.
`llms-full.txt` either contains every published Markdown page or generation
fails when its configured byte limit is exceeded.

## Browser presentation

Reuse the [XIDL website](https://xidl.netlify.app/) palette and system
typography: white background, blue accent, grouped sidebar, current-page state
and mobile navigation. Follow the
[Stripe changelog](https://docs.stripe.com/changelog) pattern of version
headings and a scan-friendly change table. Use native expandable before/after
panels and wire schemas. The overview starts with version comparisons; tables
show earlier and later contract summaries. Version menus retain logical
reference identity, and each reference links back to its related changes.
Markdown and HTML consume the same page facts.

An embedded, framework-free bundle progressively adds syntax highlighting,
source copying, line diffs, search and keyboard navigation. HTML browsing and
native details remain available without JavaScript. Use selected highlight.js
grammars and jsdiff rather than implementing tokenizers or a diff algorithm.
Assets and licenses are local, reproducibly built and checked for freshness.

## Publication ownership

Only explicit HTTP API roots publish release pages. Imported model-only units
supply reachable type pages without publishing their independent release lines.
Root API version filters do not select unrelated dependency versions. The driver
owns a per-generator path manifest, removes stale generated files after a
successful build, and preserves files outside that manifest.

## Change review

Machine facts, compatibility judgement and author prose are displayed
separately. Compatibility defaults to `Needs review` whenever transport
direction or meaning is not established. Deprecated declarations remain
referenceable. Documentation-only edits are not wire changes. Removed and added
fields are not paired as renames without evidence. Strict publication validation
rejects unreviewed changes and missing author impact or upgrade explanations.

## Validation

Per the requested workflow, implementation adds no test source. After feature
completion, validate real CLI generation for the billing example, shared types,
imports and multiple roots, lifecycle isolation, exclusions, release notes,
strict validation, deterministic rebuilds and malformed input. Inspect HTML and
Markdown links and full-index completeness. Run existing repository checks and
report environment or baseline failures separately. Two read-only reviewers
inspect real business compositions after implementation; the primary agent
verifies findings and owns all edits.

See the [implementation and acceptance report](https://github.com/xidl/xidl/blob/feat/versioned-api-docs/docs/design/versioned-api-docs-report.md) for
the primitive assessment, verified business scenarios and remaining limits.

## References

- [Issue #452](https://github.com/xidl/xidl/issues/452)
- [Plugin contract](https://github.com/xidl/xidl/blob/feat/versioned-api-docs/xidlc/src/jsonrpc/ipc.idl)
- [Version-map model](https://github.com/xidl/xidl/blob/feat/versioned-api-docs/xidl-parser/src/versioning/map/model.rs)
- [HTTP projection](https://github.com/xidl/xidl/blob/feat/versioned-api-docs/xidl-parser/src/rest_hir/model/document.rs)
- [llms.txt proposal](https://llmstxt.org/)
- [CommonMark renderer](https://docs.rs/pulldown-cmark/)
- [highlight.js](https://highlightjs.org/)
- [jsdiff](https://github.com/kpdecker/jsdiff)
- [OpenAPI nested-import bug #464](https://github.com/xidl/xidl/issues/464)
- [Documentation literal bug #465](https://github.com/xidl/xidl/issues/465)

Implementation and business acceptance: [report](https://github.com/xidl/xidl/blob/feat/versioned-api-docs/docs/design/versioned-api-docs-report.md).
