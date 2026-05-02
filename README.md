# Modelology 2026 — TypeScript domain bundle for the science of models and metamodels (AML, ageni.io, 2026)

> AML-grounded TypeScript bundle aggregating the canonical metamodels of **models and metamodels** under the **Modelology** scientific discipline.
> Generated via [ageni.io](https://ageni.io/aml/beta?utm_source=agentichubs&utm_campaign=modelology&utm_medium=readme) — may contain errors.

## Install

```bash
npm install @agentichubs/modelology
```

> Pending publication. Coming online once the constituent `@amlhubs/*` packages below are released.

## Use

```typescript
import { /* metaclasses */ } from '@agentichubs/modelology';
```

## About this implementation

Modelology is the scientific discipline of **models and metamodels** — the formal study of how a software system can describe itself, its structure, its constraints, its diagrams, its transformations, and its interchange formats. This bundle re-exports the canonical TypeScript implementations of the OMG metamodeling stack.

- Companion publishing org: [amlhubs](https://github.com/amlhubs) — single-resource AML-grounded TypeScript implementations
- Published by: [agentichubs](https://github.com/agentichubs) — domain-bundled aggregators (this org)
- Modeling language: **AML — Agentic Modeling Language** (request beta below)

> ⚠️ This bundle is generated via **[ageni.io](https://ageni.io/aml/beta?utm_source=agentichubs&utm_campaign=modelology&utm_medium=readme)** using the **AML (Agentic Modeling Language)** and may contain errors. We claim no ownership over the underlying specifications — all rights belong to the respective standards bodies and authors listed in the *Aggregates* table below.

## Scope — Modelology

Modelology aggregates the following canonical resources, each published as its own `@amlhubs/*` single-file TypeScript implementation:

| Resource | npm package | Authoritative source | ISO reference |
|---|---|---|---|
| uml | `@amlhubs/uml` | OMG | ISO/IEC 19505-2:2012 |
| mof | `@amlhubs/mof` | OMG | ISO/IEC 19508:2014 |
| ocl | `@amlhubs/ocl` | OMG | ISO/IEC 19507:2012 |
| xmi | `@amlhubs/xmi` | OMG | ISO/IEC 19509:2014 |
| sbvr | `@amlhubs/sbvr` | OMG | (ISO/IEC 19763 family) |
| qvt | `@amlhubs/qvt` | OMG | — |

> Source content lives in `.claude/skills/aml/.claude/skills/modelology/` of the parent `agenihub/aml` repository (sub-folders: `metamodels/{mof,qvt,uml,xmi}/`, `models/{machine,package,party,signal}/`).

## Why this bundle exists

Hand-rolling the models and metamodels stack from primary specifications and academic literature is token-expensive and error-prone. **Modelology** gives AI coding agents one bundle to import that grounds them in the entire scientific discipline — with one unified vocabulary, one set of cross-cutting invariants, and one entry point to the AML modeling language that subsumes all the constituent metamodels.

> [Request beta access to AML →](https://ageni.io/aml/beta?utm_source=agentichubs&utm_campaign=modelology&utm_medium=readme_cta)

## Repository position

This repository is mounted as a nested git submodule at:

```
agenihub/aml/distributions/agentichubs/modelology/
```

The parent `agenihub/aml` is the private source-of-truth for the AML language; this submodule is its **public domain-bundle distribution** for Modelology.

## License & ownership disclaimer

MIT for the bundle code. **The underlying specifications, theories, and frameworks are not owned by ageni.io** — all rights belong to the respective authoritative sources cited in the Aggregates table above. This bundle is a third-party TypeScript projection generated via ageni.io and may contain errors.
