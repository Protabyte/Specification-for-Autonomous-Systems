# Terminology and definitions

**Document:** PS-TERM · **Version:** 0.1, public draft 2 · **Status:** Experimental draft · **Class:** Normative · **Date:** December 2026

Terms defined here are used with these meanings in the [specification](SPECIFICATION.md) and in every document published with it. Where an established standard already defines a term, this document adopts that definition and names the source. A term that appears in **bold** in another normative document refers to its entry here.

The key words MUST, MUST NOT, REQUIRED, SHALL, SHALL NOT, SHOULD, SHOULD NOT, RECOMMENDED, MAY and OPTIONAL are to be interpreted as described in BCP 14 (RFC 2119, RFC 8174) when, and only when, they appear in capitals.

**How this document is arranged.** Sections 1 to 4, 6 and 7 are the general vocabulary. Some of their entries serve functionality that is reserved for later versions, such as assurance kinds other than exact and grades of re-checkability. They are kept so that each word has one meaning when that functionality is specified. Section 5 gives the terms of authority and suspension that version 0.1 uses. Section 8 gives the terms that version 0.1 adds, and says where it uses a word in a sense of its own. Where section 8 has an entry for a term that an earlier section also defines, the entry of section 8 is the one the specification uses.

## 1. Things that are specified

| Term | Definition |
|---|---|
| **Capability** | A named, versioned unit of behavior that can be observed from outside the thing that provides it. |
| **Capability specification** | The single authoritative artifact that states a capability's operations, clauses, assumptions, exclusions and observation points. |
| **Operation** | One invocable or triggerable element of a capability, with declared inputs, outputs and error categories. |
| **Clause** | One individually identified normative statement about observable behavior. Every clause has a stable identifier, a requirement level and at least one named observation point, or is marked unverifiable. |
| **Assumption** | A condition the capability specification relies on but does not itself guarantee (for example, a clock that does not run backwards). |
| **Exclusion** | Behavior the capability specification explicitly leaves unspecified. |
| **Binding** | A concrete way to reach a capability: a native API in a named language, an HTTP interface, a message channel, a tool exposed to an agent, a command line, or a user interface. |
| **Profile** | An optional normative document that adds clause kinds, observation members, evidence attributes or rules to the core. A profile applies only where it is claimed. |

## 2. Things that are observed and judged

| Term | Definition |
|---|---|
| **Subject** | The thing assessed: an implementation artifact, at one binding, in a stated configuration, identified by a cryptographic digest. |
| **Observation point** | A declared place at which behavior can be seen: a returned value, state read back afterwards, an effect received by a sink, an emitted event, a rendered view, or a recorded trace. |
| **Case** | An identified stimulus (inputs, starting state, sequence of events) together with a reference to the oracle that judges it. |
| **Observation** | A record of what was seen at the observation points when a case was applied to a subject under recorded conditions. An observation contains no judgement. |
| **Observer** | The party or tool that applies cases to a subject and records observations. |
| **Adapter** | Code that connects an observer to a subject at one binding. It calls the real subject, encodes what it sees, and holds no expected answers. |
| **Oracle** | A source of expected outcomes for a clause or case. Kinds: reference value, property, reference model, authority, statistical criterion, judgement rubric. |
| **Oracle basis** | How the oracle came to exist. `independent`: derived from a source other than the subject (a cited authority, a separate calculation, a formal model, a reading by hand). `characterization`: records what a named revision of an implementation does. A characterization oracle protects against change and is not evidence of correctness. |
| **Verdict** | The outcome of judging an observation against an oracle: `pass`, `fail`, `inconclusive`, `unverified` or `not-applicable`. |
| **Verifier** | The party or tool that judges observations against oracles and produces verdicts. |
| **Suite** | A versioned set of cases, oracles and review records for one capability specification version. |
| **Negative control** | A deliberately wrong subject, clause or record used to show that a suite, verifier or review detects what it is meant to detect. |

### 2a. Words for "not enough evidence"

These are different things and are not interchangeable. No document under this standard adds another.

| Word | What it is | Meaning |
|---|---|---|
| `unverified` | A verdict | There is no current, reviewed basis for a judgement: not run, stale, not reviewed, changed since review. |
| `inconclusive` | A verdict | The case ran on a current, reviewed basis and the observation cannot decide. |
| `not-applicable` | A verdict | The clause does not apply to this subject or binding, for a reason the specification allows. |
| `unknown` | A value of a measurement, a target or an objective result | The quantity could not be measured or is out of date. Never read as zero, as healthy or as on target. |
| "insufficient" | Not a term of this standard | Where other documents use it, it maps to `inconclusive` if the case ran, and to `unverified` if it did not. |

## 3. Things that are recorded and relied on

| Term | Definition |
|---|---|
| **Evidence statement** | An immutable record that binds a subject, a capability specification version, the clauses assessed, the observations and oracles used, the verifier, the conditions, the verdicts, an independence declaration, the applicability of the result and its stated limitations. |
| **Evidence carrier** | An envelope defined by an external standard that gives an evidence statement integrity and, where signed, authenticity. This standard defines no carrier. |
| **Applicability** | The conditions under which an evidence statement asserts its verdicts hold: subject digest, configuration, environment class, input domain, population, time window. Outside its applicability, evidence says nothing. |
| **Assurance kind** | How a verdict was reached: `exact`, `bounded`, `statistical`, `probabilistic`, `judgement` or `formal`. |
| **Independence declaration** | A structured statement of how the roles that produced a piece of evidence were separated, by authorship, information, method, organization and, for AI systems, model lineage. |
| **Re-checkability** | How far a third party can repeat the judgement: R0 asserted only; R1 integrity and authenticity checkable; R2 verdict recomputable from disclosed observations and oracles; R3 observations reproducible by re-running the subject. |
| **Claim** | An assertion by a named claimant about a subject and a capability specification version, at a stated claim level, referencing evidence statements. |
| **Claim level** | `declared` (no evidence), `self-assessed` (evidence that does not meet the independence requirements) or `independently qualified` (evidence that meets them). Only the last may be worded as conformance without qualification. |
| **Relying party** | The party that decides whether to depend on a capability or an outcome. |
| **Acceptance policy** | A versioned rule, owned by a relying party, that maps a context and a set of evidence statements to `accept`, `reject` or `defer`. |
| **Acceptance record** | A record of one evaluation of an acceptance policy: the policy version, the evidence considered, the outcome, the reasons and any obligations created. |
| **Waiver** | A recorded decision by a named authority to tolerate a known non-pass verdict until a stated date. A waived clause remains non-passing. |
| **Reproduction record** | An evidence statement by a party other than the implementer that re-ran a suite against the same subject digest, or recomputed its verdicts from disclosed observations, and reports every difference. |

## 4. Roles

One party may hold several roles. The independence declaration records which.

| Role | Responsibility |
|---|---|
| **Specifier** | Authors and maintains a capability specification. |
| **Implementer** | Produces a subject. |
| **Oracle author** | Produces expected outcomes and states their basis. |
| **Reviewer** | Approves an exact version of a case, oracle or specification and is accountable for that approval. |
| **Observer**, **Verifier** | As defined in section 2. |
| **Evidence issuer** | Assembles and, where a carrier supports it, signs an evidence statement. |
| **Claimant** | Makes a claim and is accountable for its wording. |
| **Assessor** | A party, other than the implementer, that produces evidence or a reproduction record. No appointment is implied. |
| **Reproducer** | An assessor that repeats an assessment and issues a reproduction record. |
| **Relying party** | As defined in section 3. |
| **Steward** | The party responsible for a specification's change control. |

Conformity-assessment vocabulary follows ISO/IEC 17000: *first-party* (the provider of the subject), *second-party* (a user of the subject), *third-party* (independent of both).

## 5. Authority and suspension

These entries come from the vocabulary of profiles for composition and execution, which are reserved for later versions ([scope and limitations](../SCOPE-AND-LIMITATIONS.md), section 3). Only the entries that version 0.1 uses are given here. The rest of that vocabulary is not part of this draft.

| Term | Definition |
|---|---|
| **Authority** | A bounded permission to act or to commit resources: which operations, on what, within what limits, until when. |
| **Budget** | A limit on a consumable resource (time, money, tokens, attempts, depth of delegation) attached to an authority. |
| **Governing authority** | The person, organization or body that set a constraint or an operating envelope and may change it. It does not act inside the loop it governs. |
| **Accountable party** | The named person or organization that answers for the effects in the world. Never an automated system. Every escalation path ends there. |
| **Safe suspension** | The state of work that depends on an open obligation: it causes no new effect and its checkpoint is retained unchanged. |

Two of these entries use words of the reserved profiles. An *operating envelope* is the set of conditions under which a capability may act without asking; version 0.1 states that need as the resolution points of a specification (AS-GR-1). An *escalation path* is, in version 0.1, the path of AS-GR-5.

## 6. Security and assurance words

These words are used only with the meanings below. Marketing synonyms are not used in normative text.

| Word | Meaning here | Not implied |
|---|---|---|
| **Integrity** | The bytes have not changed since a stated digest was taken. | That the content is true. |
| **Authenticity** | A stated key holder produced or endorsed the bytes. | That the key holder was honest, competent or independent. |
| **Provenance** | A record of what an artifact was derived from, by whom and how. | That the derivation was correct. |
| **Verified** | A verdict of `pass` was produced for named clauses, with a stated assurance kind, and nothing more. | Correctness outside those clauses or that applicability. |
| **Independent** | Meets the separation stated in an independence declaration. | Statistically independent errors. |
| **Conformant / conforms** | Covered by a claim at the `independently qualified` level, for the exact subject digest and specification version named. | Fitness for a purpose, security, safety or a correct outcome. |
| **Assurance** | Grounds for confidence that are stated, bounded and open to challenge. | A guarantee. |
| **Trust anchor** | A key or authority a relying party chooses to rely on. It is chosen by the relying party, never asserted by the evidence. | |
| **Tamper-evident** | Changes can be detected by a holder of the right reference. | Tamper-proof. |

The words *certified*, *guaranteed*, *proven* (outside the `formal` assurance kind), *trusted* (as a property of an artifact) and *safe* do not appear in claims made under this standard.

## 7. Relation to existing vocabularies

| This standard | IETF RATS (RFC 9334) | ISO/IEC 17000 | W3C EARL | in-toto |
|---|---|---|---|---|
| Subject | Attester / target environment | Object of conformity assessment | Test subject | Subject |
| Observation | Evidence | — | (part of) Assertion | (part of) predicate |
| Oracle | Reference values | Specified requirements | Test criterion | — |
| Verdict | (part of) Attestation result | Result of determination | Outcome | Result |
| Evidence statement | Attestation result | Statement of conformity (input to) | Assertion | Statement |
| Evidence issuer | Verifier | Conformity assessment body | Assertor | Predicate producer |
| Relying party | Relying party | — | — | Consumer / verifier |
| Acceptance policy | Appraisal policy for attestation results | — | — | Layout / policy |

The mapping is informative. Note the clash: RATS calls raw measurements "Evidence"; this standard calls them observations and reserves "evidence statement" for the judged, bound record.

## 8. Terms added for version 0.1

Used by the [specification](SPECIFICATION.md). The entries of the earlier sections keep their meaning.

| Term | Definition |
|---|---|
| **Verification strategy** | The statement, carried by a suite, of how the clauses of a specification are judged: what each judgement rests on, by what method, what counts as a failure, what is not checked, and what no rule settles. |
| **Resolution point** | A condition, listed in a specification, under which a run must stop and ask before it causes any further effect that depends on the matter. |
| **Resolution request** | A durable record that asks for an open obligation to be resolved. It names what is asked, of what kind, on what context and state, how a response will be accepted, and what is withheld until then. |
| **Reasoning request** | A resolution request whose kind is reasoning. It asks for reasoning on a stated context. It requires no AI system in routine operation. |
| **Resolver** | A party that responds to a resolution request under a grant. It may be an AI system, a deterministic program, a service, a reviewer, a person or an external workflow. |
| **Response** | What a resolver returns for a request. A response is not a resolution. |
| **Resolution** | A response that has been accepted in the way its request stated beforehand. A resolution settles one obligation. |
| **Grant** | A record by which a governing authority gives a party authority: the resolution points whose obligations it may resolve and the resolutions it may give, or the effects it may cause. A grant can be withdrawn. |
| **Safe stop** | The state, named by a specification, in which a run ends when it cannot continue, with its effects left as the specification states. |
| **Subject record** | A record that stands in for a digest where a subject has no bytes to digest: the kind of subject, the identity the issuer was given, the configuration under the issuer's control and the period of observation. |
| **Trial** | One of a fixed number of observations of the same case on the same subject and binding. Each trial carries its number. |
| **Result** | The verdicts for named clauses, with their coverage, their support and their limits. Evidence is a result bound to the specification, the suite, the judging tool and the subject it was produced with. |
| **Effect** | A change that a run causes outside its own record and working state. A run's working state is state held exclusively for that run's own execution, not made available for another party's operational use, and whose alteration does not itself alter another party's state, an output, or a place of effect. Privileged access solely for inspection or diagnosis does not by itself make it available for operational use. A change that lies neither in the run's own records nor within this boundary is an effect, whatever the run calls the state. The specification lists the places where effects may occur, and a change at any other place is an effect that the specification does not allow. Recording an event, a request or a checkpoint is not an effect. Asking a target for the outcome of an earlier effect is not an effect. |
| **Governing policy** | The rules a governing authority sets for resolving obligations: the required assurance, the limits and the paths. It is named by version and digest where it is an artifact. This standard defines no language for it. |
| **Current, lapsed** | Context is current while everything it names has the digest it had when the request was recorded. A grant is current until it is withdrawn or reaches an end that it states. A specification or an input named in a state is current while it has the digest the state names for it. What is no longer current has lapsed. A response is stale when it does not name the state and the context of its request, names others, or names context that has lapsed. A lapse is not undone: where the record shows that a thing changed after the request was recorded, the context has lapsed even if the thing later has its earlier digest again. The same conditions hold for a specification or an input named in a state as for context (AS-GR-9(b)2, AS-GR-8(c)5 to 7). Where the record shows that it changed, it has lapsed, even if it later has its earlier digest again. Where its current digest cannot be read, it is not confirmed as current and is treated as lapsed. The specification, or a binding, says where its current value is read. |
| **Binding** | A claimed interface together with the adapter that exercises the subject through it. Evidence names the interface description by digest, and the adapter by digest where there is one. |
| **Execution** | One run of a suite against one subject through one binding. A result reports one execution, and observations from two executions are never combined. |
| **Copied answer** | An expected answer taken from an implementation. A comparison with it supports a `pass` only where the answer was reviewed as the right answer for the clause, and it is reported as copied. |
| **Difference** | A recorded mismatch between what was observed and what a case expected. It is recorded whatever the verdict, and names the observation. |
| **Checkpoint** | The state from which suspended work can continue, as the specification names it. A request refers to it by digest. It is taken before the request is recorded and contains neither the request nor the run record. |
| **Completion class** | One of seven ways the record of a run can end: completed without a request; completed after resolutions that were all automated; completed after at least one resolution by a person; open in suspension; ended in the safe stop; ended outside the safe stop; not ended. It is read from the record. |

Three words are used by version 0.1 in a sense of its own.

| Word | Sense in version 0.1 |
|---|---|
| **Obligation** | A matter that a run or a verification cannot settle within its authority, its evidence or its limits. It is opened at a resolution point, or listed by a verification strategy, and it is open until a resolution is accepted or a new version of the suite settles it. |
| **Constraint** | A clause that a run, or a response, must keep, whoever imposed it. |
| **Dimensions of independence** | Authorship, context, model family and organization. "Context" asks whether the parties worked from separate information, and for an AI system whether one role could see the context of another. It covers part of what the independence declaration above calls information and part of what it calls model lineage. "Model family" is the rest of model lineage. Whether an answer was derived from the subject is reported under AS-U-8(d). Method is not a separate dimension in version 0.1. |
