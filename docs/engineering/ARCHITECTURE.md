# phionyx-openai-agents — engineering architecture

Private consolidation inspection: 27 November 2026. Existing normative and
historical documents retain their versions; this is a current developer map.

Alpha tracing adapter v0.1.0a3 converting SDK trace/span callbacks into Phionyx evidence envelopes. It is not a provider client, cognitive runtime or enforcement gate.

## Code and ownership

| Surface | Responsibility |
|---|---|
| `src/phionyx_openai_agents/processor.py` | PhionyxTracingProcessor callback lifecycle, span parent linkage, serialization and emission lock. |
| `src/phionyx_openai_agents/audit_chain.py` | Envelope store, optional signing, chain verification and export. |
| `src/phionyx_openai_agents/__init__.py` | Public adapter interface; SDK import deferred to registration. |

## Contract flow

Host Trace/Span callback -> serialized attributed event -> hash chain -> optional signature -> exported evidence. Unsigned is the default, not implicit trusted verification.

## Implementation and assurance limits

No independent truth or trust inference from a hash/signature. Tests use synthetic Trace/Span objects and do not establish real provider compatibility. Adapter identity does not become GAC identity or memory.

## Integration and review discipline

GAC–GCA owns its identity, durable cognitive state and learned methods. These
components retain their own domain/evidence ownership; optional model or framework
state never becomes GAC identity by being imported. Treat model proposals and
self-reports as fallible attributed data. Integrity/signatures do not establish
semantic truth, effective enforcement or independent observation.

A reviewer should inspect the named interface, negative controls, dependency
version and actual output before accepting a change. Preserve old failures and
source pins. This guide records inspected implementation; it does not activate
all integrations or establish customer readiness.
