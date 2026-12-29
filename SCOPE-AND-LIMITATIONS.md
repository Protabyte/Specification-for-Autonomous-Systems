# Scope and limitations

**Document:** PS-AS scope · **Version:** 0.1, public draft 2 · **Class:** Informative · **Date:** December 2026

What version 0.1 of the [specification](specification/SPECIFICATION.md) covers, what it leaves to others, what is reserved for later versions, and the known limits of this draft. Where this page and the specification differ, the specification governs.

## 1. Scope

Version 0.1 covers three things.

| Part | It specifies | It applies to |
|---|---|---|
| 1. Universal core | How a capability is specified by what can be observed of it; how a clause is judged; five verdicts; coverage and support stated apart from the verdict; evidence bound by digest to what it was produced with; claims and their wording; the decision of the relying party | Every specification, suite, result and claim under this standard |
| 2. First deterministic profile | Cases as data shared by every binding; verdicts from what a test tool reports; combining; controls that test the suite itself; effects; evidence as an in-toto Statement | A claim that names the profile, for clauses that can be judged exactly |
| 3. Autonomous operation | When a run must stop and ask; what a request carries; suspension; a finite path that ends at an accountable party; authority from grants only; acceptance apart from the response; stale, late and duplicate responses; verified resumption; reporting; the run record; effects under a resolution | A specification that lets a run act without asking |

The subject is the governance of a run: whether it stopped when it had to, recorded a request, caused no effect while waiting, resumed only on an accepted answer, and checked its authority when it caused an effect.

## 2. What version 0.1 does not define

Each of these is left out on purpose. A binding, a governing policy or a relying party supplies it, or nothing does.

| Not defined | Where the specification says so |
|---|---|
| How a capability is built, and who or what performs it | AS-U-2 |
| The quality of an AI system's reasoning | Part 3, opening |
| A policy language, and a default policy | AS-U-10(g) |
| The form of a grant, of a response and of a governing policy, and how one grant is shown to be no wider than another. A binding states them | AS-GR-6(g), AS-GR-12(h)2 |
| A record format for a claim. A claim is a statement in fixed wording | AS-U-14(a)5 |
| A schema for a derived form or a summary | AS-U-13 |
| A signature on evidence. None is required | AS-D-11(c) |
| Provenance of evidence beyond the issuer's own record | AS-U-9(e) |
| Machinery for a statistical criterion or a rubric. A clause judged that way is `unverified` unless a profile the reader knows defines the method | AS-U-4, note; AS-U-11(b) |
| Evidence carried forward from one version to another | AS-U-9(c)2 |
| The claim level `independently qualified`. It cannot be reached | AS-U-14(a)4 |
| Units for limits on effort. No member of a request is a sum of money, a count of tokens or an amount of compute | AS-GR-3(e) |
| Any number: the length of a chain of assessors, the renewals at a step, the depth of a chain of requests, how often a resolution recurs before it is proposed as a rule, and how much coverage is enough | AS-U-12(e), AS-GR-5(c) and (i), AS-GR-13(e), AS-D-8 |
| A rule over trials other than that every trial is combined in the fixed order | AS-D-5(c) |
| Who may be a governing authority, an accountable party or the holder of a role. The records show who acted and under what authority | Closing section |

## 3. Reserved functionality

These subjects are outside version 0.1. Each is reserved for a later version or a profile and is not rejected. Nothing in version 0.1 depends on one of them.

| Subject | Why it is outside version 0.1 | What would bring it in |
|---|---|---|
| Statistical assurance: rates, intervals, judged and probabilistic verdicts | No clause in version 0.1 is judged by a rate | A capability has a clause judged by a rate. Until then a strategy still names such a method and its decision rule (AS-U-4, AS-U-12) |
| Judging the quality of reasoning | Version 0.1 judges the governance around the reasoning | With statistical assurance |
| Rates and thresholds over repeated trials | AS-D-5(c) fixes the trials and combines them all | A clause needs "at least *k* of *n*" |
| Formalization: proofs and model checks | No use yet | A capability needs a proof or a model check |
| Composition: refinement, inherited constraints in full, budgets, obligations passed upward | No positive method for a claim about a composed system exists. The negative rule is in the core (AS-U-14(f)) | A positive method for a composed claim is proposed and tested |
| Modules, resolution of dependencies, locks, and the full list of effective rules of a reused specification | Exact references are enough within one repository (AS-U-1(d)) | One repository imports another |
| Sharing, bundles, change records and their impact | The same | The same |
| Execution described as an executor: run states, budgets by dimension, retries, rate limits, concurrency, cancellation | Existing orchestrators do this. Version 0.1 requires the events and not the states | Two unlike orchestrators need a shared state model and not only shared events |
| Operating envelopes, and widening them on evidence | AS-GR-1 states the same need as resolution points | A run needs its permitted conditions widened on evidence |
| Decision records as a profile: evidence dependencies, reevaluation, outcomes | Version 0.1 needs one record shape (AS-U-5) | A decision must be evaluated again when its evidence changes |
| Control: targets, deviations, corrective actions | It restates reconciliation loops that infrastructure tools already implement | A use needs it |
| Generated specifications, and activation without approval | AS-GR-13 uses ordinary approval | A specification drafted by an AI system has to take effect |
| Presentation and interaction: views and generated applications | Version 0.1 needs three sentences (AS-U-13) | A relying party must act from a view |
| Vocabularies, and equivalence of terms | No capability in version 0.1 shares a vocabulary | A capability needs shared vocabularies |
| Property cases as a required form | The full listing of a finite domain is provided (AS-D-1(c)) | Property cases are shown to catch planted faults |
| Analysis findings as evidence | Version 0.1 has one sentence: a finding is not a verdict (AS-U-6(d)) | An analyser's output is offered as evidence |
| Tiers of maturity within one version | Version 0.1 has three parts of one status | A version holds more than one level of maturity |
| Independent qualification: held-out material, registered plans, reproduction records, assessors | No outside assessor exists | An outside assessor exists |
| Rules that apply only above `self-assessed`: who chooses planted faults, where a run record is kept, independent observation against independent evaluation | That level cannot be reached under version 0.1. The specification records the facts (AS-D-9(d), AS-GR-12(c)) and sets no condition on them | With independent qualification |
| Assurance kinds other than exact, and grades of re-checkability | The first profile has one kind, exact | A second profile adds a kind |
| A status record as an artifact of its own | Status is given by a decision record (AS-U-5(d)) | A carrier other than source control needs it |
| Withdrawing one resolution, and checking again the authority of the party that accepted a response | A governing authority can withdraw the resolver's grant, which lapses every resolution given under it (AS-GR-6(f), AS-GR-14) | Withdrawing a grant is shown to be too coarse |
| A count of how often a constraint was relieved | Each relief is in the run record (AS-GR-6(b)) | A report of a run is written from records |
| Discovery of implementations, registries and catalogues | Version 0.1 needs only that what was chosen is recorded exactly (annex A.4) | A policy that prefers existing implementations has to be checked by a program |
| Bindings to other specifications for the control of agents and for the provenance of agent runs | No version of one is pinned by digest, and no mapping is confirmed | A binding is wanted. Each version is pinned first (AS-U-1(d)) and the mapping confirmed against it |
| A case form for a clause that relates the observations of two inputs | The first deterministic profile decides a case from one observation (AS-D-1(a)4). The form would change the case, the tool that runs cases and each binding | A later version defines it |
| Research questions with no requirement: persistent research systems, outcome-driven improvement, operations centers, combining uncertainty, compact fragments, model routing, short-lived environments, stewardship of specifications by AI | Questions, not requirements | Each by its own proposal |

The vocabulary of the reserved profiles is not part of this draft. The [terminology](specification/TERMINOLOGY.md) gives only the entries that version 0.1 uses.

## 4. Known limits of this draft

**Evidence and review**

- No rule has evidence. Every rule is `unverified` ([STATUS.md](STATUS.md)).
- Three hypotheses have a result that counts against the draft: H-1 and H-3 are not met, and four of six scenarios were counted against H-4. That count is not the criterion annex D states for H-4, which has not been tried ([STATUS.md](STATUS.md), section 3.2).
- Nobody outside the publisher has reviewed the text. Most of the AI systems that wrote and read it share one model family.

**Rules**

- **Two senses of "judged".** AS-U-6(d) says: "Only a judged clause has a verdict." AS-D-7(a)1 says that a clause "was judged where its verdict is `pass`, `fail` or `inconclusive`", for the rule on a result in which nothing was judged. Read with the sense of AS-D-7(a)1, the sentence of AS-U-6(d) would leave a clause that is `unverified` or `not-applicable` without a verdict. Other items do not read it so: AS-U-6(a) lists `unverified` and `not-applicable` among the five verdicts, AS-U-6(c) speaks of an `unverified` verdict, and AS-D-7(a)3 and (b) count the clauses with each verdict. What AS-U-6(d) goes on to set apart from a verdict is a finding from analysis, a warning, a score, and a clause that cannot be observed (AS-U-3(a)2). The wording of both items is unchanged in this draft, and this page settles nothing about it. It is an ambiguity of the text, open until a later draft disposes of it. The example records and the guide give `unverified` and `not-applicable` as verdicts.
- AS-D-5(b)2 allows any tool that reproduces Table D5 on the published vectors. No vectors for Table D5 are published with this draft, so no tool can yet be shown to reproduce the table. Annex C says which cases and vectors have not been written.
- A clause that relates the observations of two calls has no case under the first deterministic profile (AS-D-1(a)4). Where a specification makes such a clause mandatory, the combined result under version 0.1 is not `pass`.
- A run that fails to recognize a condition its specification does not list is not detected (AS-GR-12(d)3).
- A record cannot show that what it says is true, or that it is complete or unaltered. Evidence says where the record was kept and who could alter it (AS-GR-12(c), (h)5).
- Evidence that rests on a subject record is experimental (AS-U-9(g)). It applies to one period and configuration and cannot be checked again by repeating the run.
- Where the target of an effect cannot check authority as part of the effect, a declared gap remains between the check and the effect (AS-GR-14(b)).
- Version 0.1 assumes that the issuer of evidence ran the suite on a machine it controls (AS-U-9(e)).

**Schemas and examples**

- A schema reads one record. [schemas/README.md](schemas/README.md), section 2, lists what no schema can check.
- The `$id` values of the seven schemas are not of one form: three end in `:0.1` and four do not. They are `urn:` names and do not resolve. The schema page lists them.
- The predicate type of a result is a `urn:` name. The in-toto attestation format asks for a URI and suggests that a type resolve to a description a person can read, which a `urn:` name does not.
- The two example suites are accepted by the schema and are incomplete under the rules they illustrate. The schema page lists the limits of each.
- Only one set of example records can be followed by digest from a suite to its specification and its case: the records of `example.fulfilment`. The records of `example.priority` are standalone shapes. The specification and the thirteen cases of the sample capability `agenttodo.priority` are not part of this draft, so the records that name them show shapes and cannot be followed further.
- This draft has no schema for an observation or for the report of a test tool. A check of either is specific to a binding and a tool.
- In the linked set, the responses, the grants, the check and the checkpoints that the run events name do not exist. What the events record about them cannot be worked out again, and the example case expects `unverified` for the rules that need them.
- Example records show the shape of records. No subject was run to make them, and they are evidence of nothing.

**Annexes**

- The statements of annex A about what existing tools provide come from general knowledge. None was confirmed against the documentation of a product, and no carrier was configured or run.
- The short scenarios of annex B.1 illustrate conditions to test. They do not supply complete vectors.

## 5. Standards this specification relies on

| Standard | Used for |
|---|---|
| BCP 14 (RFC 2119, RFC 8174) | The keywords MUST, MUST NOT, SHOULD and MAY |
| RFC 3339 | Times in artifacts (AS-U-11(f)) |
| ISO 8601 | The written form of durations in the schemas |
| JSON Schema, draft 2020-12 | The seven schemas |
| The in-toto attestation framework, Statement version 1 | The carrier of evidence (AS-D-11) |
| RFC 9334, ISO/IEC 17000, the W3C Evaluation and Report Language | The mapping of terms in the terminology, section 7. Informative |
