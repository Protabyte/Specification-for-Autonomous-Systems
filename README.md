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
- **Software is published separately.** The schemas describe records. No verifier, recorder or policy evaluator is part of this draft.
- **It may change.** Rule identifiers are never reused or renumbered. No other compatibility between drafts is promised.

## Getting the exact draft

The [public draft 2 prerelease](https://github.com/Protabyte/Specification-for-Autonomous-Systems/releases/tag/public-draft-2) contains the publication snapshot at [`858bae6`](https://github.com/Protabyte/Specification-for-Autonomous-Systems/tree/858bae646a8e144967701f936f91577b6096cd83). [Download and verify Draft 2](#download-and-verify-public-draft-2) to get the original files. The manifest on `main` differs because the documentation has changed since publication.

The [public draft 1 prerelease](https://github.com/Protabyte/Specification-for-Autonomous-Systems/releases/tag/public-draft-1) contains the exact snapshot that Protabyte CLI 0.1.0rc1 requires for validation and inspection. [Download and verify Draft 1](#download-and-verify-public-draft-1).

### Download and verify public draft 2

Save the [Draft 2 source archive](https://github.com/Protabyte/Specification-for-Autonomous-Systems/releases/download/public-draft-2/Protabyte-Specification-0.1-public-draft-2.tar.gz) and [SHA-256 checksum](https://github.com/Protabyte/Specification-for-Autonomous-Systems/releases/download/public-draft-2/Protabyte-Specification-0.1-public-draft-2.tar.gz.sha256) in the same empty directory, or run these commands there. The checksum applies only to the named archive. GitHub’s automatic “Source code” downloads have different checksums.

```sh
base=https://github.com/Protabyte/Specification-for-Autonomous-Systems/releases/download/public-draft-2
curl -fLO "$base/Protabyte-Specification-0.1-public-draft-2.tar.gz" &&
  curl -fLO "$base/Protabyte-Specification-0.1-public-draft-2.tar.gz.sha256"
```

The expected archive SHA-256 is `c9322491c59a5a3469db717eb27bee516bcf271a572b851dd56b1efa20a45d39`.

From the directory containing both files, verify the archive before extracting it. The remaining commands check the Draft 2 manifest against its published SHA-256 digest and then check every file it lists.

```sh
shasum -a 256 -c Protabyte-Specification-0.1-public-draft-2.tar.gz.sha256 &&
  tar -xzf Protabyte-Specification-0.1-public-draft-2.tar.gz &&
  cd Protabyte-Specification-0.1-public-draft-2 &&
  echo 'd19cca0102bc2601c5be89cd6f999a96e9719bd0170a3ce6518e32a263f95e80  MANIFEST.sha256' | shasum -a 256 -c - &&
  shasum -a 256 -c MANIFEST.sha256
```

Expect `OK` for the archive, `MANIFEST.sha256` and all 217 listed files. If any check fails, stop and download both files again into a fresh directory.

## Changes since public draft 1

Annex B.1 makes the timing and sequence of events explicit in B1, B9 and D2. Five illustrative results now include the combined reason `nothing-judged` required by AS-D-7. The [developer guide](guide/DEVELOPER-GUIDE.md) works through verdict combinations and distinguishes a recorded run from the result of testing it. The requirements, rule identifiers and schema validation constraints are unchanged.

## Checking a draft and its records

The [Protabyte CLI 0.1.0rc2 prerelease](https://github.com/Protabyte/Protabyte-CLI/releases/tag/0.1.0rc2) reads local files and returns JSON. Its commands work offline and leave the files unchanged.

- `draft check` compares an export with `MANIFEST.sha256` and reports missing, extra or changed files. Supply `--expected-manifest-sha256` to check the manifest itself against a known digest.
- `spec validate` checks the structure of a JSON record against one of the seven schemas.
- `spec inspect` validates a specification record, then shows its clauses, observation points, assumptions, exclusions, effects and resolution points.

For `spec validate` and `spec inspect`, match the CLI to the publication snapshot. Each version requires its exact manifest. An export of `main` has a different manifest.

| CLI | Required specification |
|---|---|
| [0.1.0rc2](https://github.com/Protabyte/Protabyte-CLI/releases/tag/0.1.0rc2) | [Public draft 2](#download-and-verify-public-draft-2) at `858bae6` |
| [0.1.0rc1](https://github.com/Protabyte/Protabyte-CLI/releases/tag/0.1.0rc1) | [Public draft 1](#download-and-verify-public-draft-1) at `796b977` |

In the [greeting walkthrough](https://github.com/Protabyte/Protabyte-CLI/blob/0.1.0rc2/README.md#try-it-with-a-greeting), the CLI can show the clause that requires a program to print `Hello`. It does not run the program, judge evidence or assess conformance.

### Download and verify public draft 1

Save the [source archive](https://github.com/Protabyte/Specification-for-Autonomous-Systems/releases/download/public-draft-1/Protabyte-Specification-0.1-public-draft-1.tar.gz) and [SHA-256 checksum](https://github.com/Protabyte/Specification-for-Autonomous-Systems/releases/download/public-draft-1/Protabyte-Specification-0.1-public-draft-1.tar.gz.sha256) in the same empty directory, or run these commands there. The checksum covers only the named prerelease archive. GitHub’s automatic “Source code” downloads have different checksums.

```sh
base=https://github.com/Protabyte/Specification-for-Autonomous-Systems/releases/download/public-draft-1
curl -fLO "$base/Protabyte-Specification-0.1-public-draft-1.tar.gz" &&
  curl -fLO "$base/Protabyte-Specification-0.1-public-draft-1.tar.gz.sha256"
```

The expected archive SHA-256 is `8e0e445a523f564e47902640d27f67f29813430836560811b0286fab0b0c83b7`.

From the directory containing both files, check the archive before extracting it, then verify the contents against the included manifest.

```sh
shasum -a 256 -c Protabyte-Specification-0.1-public-draft-1.tar.gz.sha256 &&
  tar -xzf Protabyte-Specification-0.1-public-draft-1.tar.gz &&
  cd Protabyte-Specification-0.1-public-draft-1 &&
  shasum -a 256 -c MANIFEST.sha256
```

Expect `OK` for the archive and all 217 files listed in `MANIFEST.sha256`. If any check fails, stop and download both files again into a fresh directory.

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
| [INVENTORY.md](INVENTORY.md), [MANIFEST.sha256](MANIFEST.sha256) | Record | Files in this repository revision and their SHA-256 digests |
| [LICENSE.md](LICENSE.md), [NOTICE.md](NOTICE.md), [CONTRIBUTING.md](CONTRIBUTING.md) | Notice | Licence, attribution and authorship, and how to comment |

Where a schema and a rule disagree, the rule governs and the schema has a defect. Where an informative document and a normative one disagree, the normative one governs.

## What it is not

- Not a framework, a rule engine, a test framework or an agent platform.
- Not a new language, envelope, signature scheme, policy language, workflow engine or agent protocol. It binds to standards that exist: BCP 14, RFC 3339, JSON Schema 2020-12 and the in-toto attestation format.
- Not a description of any product.

## Checking this copy

[MANIFEST.sha256](MANIFEST.sha256) lists the SHA-256 digest of every other file in this revision. Run the check from the exported directory.

```
shasum -a 256 -c MANIFEST.sha256
```

An export matches this revision if every line reports `OK` and the directory contains no extra files. The CLI’s `draft check` tests both conditions.

## Publisher, licence and comments

Published by Protabyte, LLC, which is its copyright holder and founding steward. Copyright © 2026 Protabyte, LLC. Licensed under [Creative Commons Attribution 4.0 International](LICENSE.md). [NOTICE.md](NOTICE.md) says how to attribute the work, how it was written and what the licence does not cover. [CONTRIBUTING.md](CONTRIBUTING.md) says how to comment.
