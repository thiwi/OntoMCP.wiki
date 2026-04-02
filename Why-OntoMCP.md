# Why OntoMCP?

A common question is: why expose ontology knowledge through an MCP server instead of letting an agent read raw `.ttl` files directly?

Short answer: OntoMCP turns ontology semantics into deterministic, execution-backed artifacts that agents can use reliably.

## 1) Prevent data-model hallucinations

LLM coding agents can read Turtle, but they often misapply OWL/SHACL constraints when generating code.

OntoMCP reduces this failure mode by compiling ontology definitions into deterministic outputs:

- JSON Schema
- Zod code snippets
- structured semantic context

These outputs are significantly more reliable for code generation than raw RDF triples.

## 2) Runtime validation instead of guesswork

Without server-side tooling, agents effectively have to "simulate" SHACL reasoning in natural language.

OntoMCP provides `validate_payload_against_ontology`, so an agent can validate real JSON payloads (via AJV against compiled schema) before implementing or finalizing API code.

This shifts error detection from model guesswork to deterministic runtime checks.

## 3) Lower context load and complexity

Enterprise ontologies can be large and highly connected.

Instead of pushing large graph fragments into the model context window, OntoMCP offers targeted tools. For example, `get_entity_graph_context` returns a bounded summary for one entity:

- local relations
- cardinality signals
- warning hotspots

This improves focus, latency, and reliability.

## 4) Safer handling of cycles and RDF edge cases

Ontologies frequently contain recursive/cyclic relations (for example, in credit-risk-style domains).

OntoMCP’s compiler handles these cases and emits cycle-safe structures (for example, `z.lazy(...)` in Zod).

For unsupported semantics (such as `owl:propertyChainAxiom`), OntoMCP degrades behavior in a controlled way (for example, safe fallbacks) instead of leaving interpretation to ad hoc model assumptions.

## 5) Better contract between ontology and generated code

Direct `.ttl` reading assumes the model can consistently act as:

- RDF parser
- ontology reasoner
- SHACL validator

In practice, this is fragile.

OntoMCP provides a stable contract for agents: query tools, schema artifacts, and validation endpoints designed for implementation workflows.

## 6) CI-friendly ontology quality gates

OntoMCP is not only a runtime MCP server; it also supports CLI lint workflows.

With `ontomcp lint <ontologyDir> --fail-on-warnings`, teams can fail CI early when ontology warnings are introduced, instead of discovering semantic drift later during implementation.

## Practical takeaway

Use raw ontology files as the source of truth for domain modeling, and use OntoMCP as the execution layer that converts that truth into reliable build-time and runtime artifacts for AI-assisted development.
