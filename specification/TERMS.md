# Terms

**Document:** PS-AS terms · **Version:** 0.1, public draft 2 · **Class:** Informative · **Date:** December 2026

A reading aid for [SPECIFICATION.md](SPECIFICATION.md). Each term has one line and the place that fixes it. The definitions are in [TERMINOLOGY.md](TERMINOLOGY.md): section 8 for the terms version 0.1 adds, and the earlier sections for the rest. Where this page and that document differ, that document governs. This page adds no requirement.

## 1. Things

| Term | In one line | Fixed by |
|---|---|---|
| **Artifact** | A specification, a case, a suite, a result, a decision record, a request or a run event: a record in a form this draft defines. A raw fixture is input data and not an artifact | AS-U-11(e), AS-D-1(d) |
| **Capability** | What a subject is required to do, stated by what can be observed | AS-U-1 |
| **Specification** | The artifact that states a capability as clauses | AS-U-1 |
| **Clause** | One requirement of a specification, with its level, what must be observable, where, and its source | AS-U-1(b) |
| **Subject** | The thing judged: an implementation, or a system that ran. A test can be a subject too, when a vector is used to judge it | AS-U-2, AS-U-9 |
| **Observation point** | A place the specification names at which a subject's behaviour or effects can be seen | AS-U-1(b), AS-U-3 |
| **Binding** | A claimed interface together with the adapter that exercises the subject through it | AS-D-4(d) |
| **Observation** | A record of what was seen. It carries no judgement | AS-D-3, AS-GR-12(a) |
| **Case** | An input, or a fixture, with what decides the outcome: an expected answer or a named check | AS-D-1 |
| **Raw fixture** | A file of bytes that reaches the subject unchanged. It may be malformed on purpose | AS-D-1(d), (e) |
| **Copied answer** | An expected answer taken from an implementation. It supports a `pass` only when reviewed, and is reported as copied | AS-U-4(c), AS-U-8(d) |
| **Suite** | The cases for a specification, with the verification strategy | AS-U-12, AS-D-2 |
| **Verification strategy** | The suite's statement of how each clause is judged, what that rests on, which controls test the suite, what is not covered, and what is unresolved | AS-U-12(b) |
| **Control** | A check on the suite itself: a subject believed correct, one that does nothing, a planted fault, an emptied check | AS-D-9 |
| **Informed case** | For one planted fault: a case of the suite whose input was chosen by a party that knew what that fault changes. A fault that only such cases catch is caught, and the result marks it | AS-D-9(d)3, (e)6 |
| **Execution** | One run of a suite against one subject through one binding. A result reports one execution | AS-D-5(c) |
| **Trial** | One of a fixed number of observations of the same case in one execution | AS-D-5(c) |
| **Difference** | A recorded mismatch between what was observed and what a case expected, whatever the verdict | AS-D-5(d) |
| **Result** | The verdicts for named clauses, with coverage, control outcomes and limits | AS-U-6 to AS-U-8 |
| **Evidence** | A result bound to the exact specification, suite, tool, binding and subject it was produced with | AS-U-9 |
| **Subject record** | What stands in for a digest where a subject has no bytes to digest | AS-U-9(g) |
| **Claim** | A statement, at a stated level, that a subject meets named clauses through a named binding | AS-U-14 |
| **Decision record** | The record of a party's decision: who, under what authority, about which digests, with what outcome | AS-U-5 |

## 2. Part 3

| Term | In one line | Fixed by |
|---|---|---|
| **Run** | One execution of a capability that may act without asking | Part 3, opening |
| **Run record** | The ordered events of a run. It is an observation | AS-GR-12 |
| **Effect** | A change a run causes anywhere other than in its own records and its working state. A run's working state is state held exclusively for that run's own execution, not made available for another party's operational use, and whose alteration does not itself alter another party's state, an output, or a place of effect. Privileged access solely for inspection or diagnosis does not by itself make it available for operational use. A change that lies neither in the run's own records nor within this boundary is an effect, whatever the run calls the state. The specification lists the places where effects may occur, and a change at any other place is an effect it does not allow. Writing the run's own records, and asking a target what happened, are not effects | AS-GR-1(d), AS-D-10(b) |
| **Resolution point** | A condition, listed by the specification, under which a run must stop and ask | AS-GR-1 |
| **Obligation** | A matter a run or a verification cannot settle within its authority, evidence or limits. It is open until a resolution is accepted, or a later suite settles it | AS-GR-2, AS-U-12(b)6 |
| **Constraint** | A clause that a run, or a response, must keep | AS-GR-3(a)11 |
| **Resolution request** | The durable record that asks for an open obligation to be resolved | AS-GR-3 |
| **Context** | What a resolver is given to answer a request, listed by name and digest | AS-GR-3(d) |
| **Checkpoint** | The state from which suspended work can continue. A request names it by digest | AS-GR-3(a)6, (g) |
| **Resolver** | A party that responds to a request under a grant. It may be a program, an AI system, a service or a person | AS-GR-6, AS-GR-10 |
| **Response** | What a resolver returns. It is not a resolution | AS-GR-7(a) |
| **Resolution** | A response that was accepted as its request stated beforehand. It settles one obligation | AS-GR-7, AS-GR-13(a) |
| **Grant** | The record by which a governing authority gives a party authority | AS-GR-6 |
| **Governing authority** | Whoever set a constraint or issued a grant | AS-GR-6(a) |
| **Accountable party** | The person or organization that answers for the effects, at which every path ends | AS-GR-5(e) |
| **Governing policy** | The rules a governing authority sets for resolving obligations. This draft defines no language for it | AS-GR-3(b) |
| **Path, step** | The finite, ordered list of resolvers for a resolution point, each with a response time | AS-GR-5 |
| **Renewal** | A new request that replaces one whose response was rejected only as stale | AS-GR-5(c) |
| **Safe stop** | The state, named by the specification, in which a run ends when it cannot continue | AS-GR-5(f) |
| **Completion class** | One of seven ways a run's record can end, read from the record and not declared by the run | AS-GR-11(a) |

## 3. Words with more than one sense

| Word | The senses, kept apart |
|---|---|
| **State** | *The state a request refers to* is a checkpoint, named by digest. *The state of a request* (pending, assigned, and so on) is a name for what the run record shows, and no party sets it |
| **Acceptance** | *Acceptance by a relying party* is a decision about evidence (AS-U-10). *Acceptance of a response* turns a response into a resolution (AS-GR-7). The first can tolerate a verdict. Neither changes one |
| **Verdict** | Of a case, of a clause, or of a whole suite (the combined result). The same five values, combined in a fixed order (AS-D-6) |
| **Current** | Of *context*: everything it names still has the digest it had when the request was recorded, and the record shows no change since. Of a *grant*: not withdrawn and not past an end it states. Of a *specification* or an *input* named in a state: it still has the digest the state names for it, and the record shows no change since. A change is not undone when the earlier digest returns, and a digest that cannot be read counts as a lapse, as for context. The specification, or a binding, says where its current value is read (AS-GR-9(b)2, AS-GR-8(c)5 to 7). Of a *version*: the draft does not use the word this way. A version that was superseded is still the bytes its digest names |
| **Lapsed, stale, late** | Context or a grant *lapses*. A response is *stale* when it names lapsed or other context or state. A response is *late* when it comes from a step that no longer holds the request, or after a time limit |
| **Verification** | The work of judging a subject under a suite. An obligation *found while verifying* is a gap in the suite, such as a missing answer, and not a finding about the subject |
| **Review** | A decision record that approves or rejects exactly the bytes it names (AS-U-4(d)). A reading by a person or an AI system that produces findings is not a review in this sense |
| **Independent** | Not used alone. The draft states four dimensions of separation one by one: who wrote what (authorship), what each party was given (context), which model family an AI system belongs to, and which organization a party answers to. Each is stated as separated, not separated or not declared, and one that is not declared is read as not separated. "Demonstrated" means the evidence rests on something that shows the separation. "Declared" means it rests on a statement alone. This draft does not say what counts as showing it (AS-U-9(d)) |
| **Record** | *Run record*: the events of a run. *Subject record*: what names a subject that has no digest. *Decision record*: a decision. *The record of effects*: what the place where an effect occurs keeps, such as a target's own log |
| **Resolution point** | A condition, not a moment and not a component. A run is "at" a resolution point while the condition holds |
