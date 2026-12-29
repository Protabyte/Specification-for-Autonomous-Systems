# Protabyte — Specification for Autonomous Systems

**Version 0.1 · Public draft 2 · Experimental · December 2026**

An implementation-independent specification for systems that act without asking, within limits that someone else set, and that stop and ask when they reach those limits. It states what such a system must record and must not do, and which records a judgement of it rests on. It does not say how to build such a system.

| Part | Subject | Rules |
|---|---|---|
| 1. Universal core | Specifications and clauses, judging methods, five verdicts, coverage, evidence, claims, and the decision of the relying party | AS-U-1 to AS-U-14 |
| 2. First deterministic profile | Cases as data, exact judging, controls on a suite, effects, and the carrier of evidence | AS-D-1 to AS-D-11 |
| 3. Autonomous operation | Resolution points, requests, suspension, authority by grant, acceptance of responses, verified resumption, and the run record | AS-GR-1 to AS-GR-14 |

## Status

This is an experimental draft, published for review. [Annex D](specification/ANNEXES.md#annex-d-hypotheses-and-experiments) lists the six experiments, what would count against each hypothesis and how the draft would change in response.

- **No rule has supporting evidence.** Every rule is `unverified`, in the sense the specification gives that word. [STATUS.md](STATUS.md) reports the experiments made so far, including those with a negative result.
- **It is not a certification** and not a conformance programme. It does not state that any system is autonomous, safe, secure, compliant or fit for a purpose, and it forbids claims that say so (AS-U-14).
- **No software is published with it.** The schemas describe records. No verifier, recorder or policy evaluator is part of this draft.
- **It may change.** Rule identifiers are never reused or renumbered. No other compatibility between drafts is promised.

## Changes since public draft 1

Annex B.1 makes the timing and sequence of events explicit in B1, B9 and D2. Five illustrative results now include the combined reason `nothing-judged` required by AS-D-7. The [developer guide](guide/DEVELOPER-GUIDE.md) works through verdict combinations and distinguishes a recorded run from the result of testing it. The requirements, rule identifiers and schema validation constraints are unchanged.

## Documents

| Document | Class | Contents |
|---|---|---|
| [specification/SPECIFICATION.md](specification/SPECIFICATION.md) | Normative | The rules, in three parts |
| [specification/TERMINOLOGY.md](specification/TERMINOLOGY.md) | Normative | Terminology and definitions |
| [schemas/](schemas/README.md), the seven `*.schema.json` files and the schema page | Normative | Seven JSON Schema 2020-12 schemas for the records the rules define, and what they do not check |
| [schemas/examples/](schemas/README.md) | Informative | 193 illustrative example records, which the schemas must accept or refuse as each file name says, and four raw fixtures. They show shapes and are evidence of nothing |
| [specification/TERMS.md](specification/TERMS.md) | Informative | The terms in one line each, with the rule that fixes each |
| [specification/ANNEXES.md](specification/ANNEXES.md) | Informative | Bindings to existing tools, worked examples, how each rule can be checked, and the hypotheses the draft rests on |
| [guide/DEVELOPER-GUIDE.md](guide/DEVELOPER-GUIDE.md) | Informative | Where an implementer starts, with the example records |
| [SCOPE-AND-LIMITATIONS.md](SCOPE-AND-LIMITATIONS.md) | Informative | Scope, exclusions, reserved functionality and known limits |
| [STATUS.md](STATUS.md) | Informative | Publication status and experimental results |
| [INVENTORY.md](INVENTORY.md), [MANIFEST.sha256](MANIFEST.sha256) | Record | Every file of this draft, and its SHA-256 digest |
| [LICENSE.md](LICENSE.md), [NOTICE.md](NOTICE.md), [CONTRIBUTING.md](CONTRIBUTING.md) | Notice | Licence, attribution and authorship, and how to comment |

Where a schema and a rule disagree, the rule governs and the schema has a defect. Where an informative document and a normative one disagree, the normative one governs.

## What it is not

- Not a framework, a rule engine, a test framework or an agent platform.
- Not a new language, envelope, signature scheme, policy language, workflow engine or agent protocol. It binds to standards that exist: BCP 14, RFC 3339, JSON Schema 2020-12 and the in-toto attestation format.
- Not a description of any product.

## Checking this copy

[MANIFEST.sha256](MANIFEST.sha256) lists the SHA-256 digest of every other file of this draft. From the folder that holds it:

```
shasum -a 256 -c MANIFEST.sha256
```

A copy is this draft where every line reports `OK` and the folder holds no other file.

## Publisher, licence and comments

Published by Protabyte, LLC, which is its copyright holder and founding steward. Copyright © 2026 Protabyte, LLC. Licensed under [Creative Commons Attribution 4.0 International](LICENSE.md). [NOTICE.md](NOTICE.md) says how to attribute the work, how it was written and what the licence does not cover. [CONTRIBUTING.md](CONTRIBUTING.md) says how to comment.
