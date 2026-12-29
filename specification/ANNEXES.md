# Annexes

**Document:** PS-AS annexes · **Version:** 0.1, public draft 2 · **Class:** Informative · **Date:** December 2026

Informative companions to the [specification](SPECIFICATION.md). Nothing here is a requirement.

| Annex | Contents |
|---|---|
| A | Bindings to existing tools |
| B | Worked examples |
| C | How each rule can be checked |
| D | Hypotheses and experiments |

**Reading depth.** Every statement in annex A about what existing tools provide comes from general knowledge of such tools at the end of 2026. None was confirmed against the documentation of a product, and no tool or carrier was configured or run for these annexes. Each statement must be confirmed against current documentation before anyone relies on it. The statement about in-toto is the exception: the result schema was compared with the public pages of the in-toto attestation specification, version 1, which were not read in full ([schemas](../schemas/README.md), section 4).

## Annex A. Bindings to existing tools

The standard binds to tools that exist and builds none. A binding says how a record of the standard is carried by a tool, and nothing more.

### A.1 What already exists

| Kind of tool | It already provides | Version 0.1 uses it for | Version 0.1 adds |
|---|---|---|---|
| Native test frameworks, mutation tools, property-testing libraries | Running cases, isolating failures, reporting outcomes, planting faults, exploring inputs | Observing and judging (AS-D-4, AS-D-5, AS-D-9) | The shared case file and Table D5 |
| Interface descriptions | Data shapes, operations, errors | AS-D-4 | Nothing |
| Source control with review | Versions; a review bound to an exact commit; history that is hard to rewrite quietly | Review, status and correction records (AS-U-4(d), AS-U-5) | The mapping in A.3, which no project has confirmed |
| Continuous integration | A run bound to an exact commit; required checks; protected environments with named approvers | Conditions of an observation; acceptance; approval by a named role (AS-U-10, AS-GR-7(d)) | Nothing. This is a mapping on paper |
| Tools that plan a change before applying it | A proposed change shown before it takes effect; refusal to apply a plan made against state that has since changed | The precedent for AS-GR-8, AS-GR-9 and AS-GR-14 | Nothing |
| Workflow engines and agent frameworks | Waiting without a live process, timers, retries, resuming from a checkpoint, a task state that means "input required" | AS-GR-4, AS-GR-5, AS-GR-9 | The events of AS-GR-12 |
| Identity and policy tools | Scoped grants, delegation, comparison of one policy with another | AS-GR-6 | Nothing. Version 0.1 defines no grant language |
| Attestation formats | A statement about an exact artifact, optionally signed | AS-D-11 | A small result type, so that five verdicts keep their meaning |

### A.2 Part 3 against three kinds of carrier

| Rule | A pull request with required checks | A workflow engine with a callback or signal | An agent framework with interrupt and resume |
|---|---|---|---|
| AS-GR-2 request recorded | Review request, pending check | A task waiting on a token | Interrupt with a payload |
| AS-GR-4 survives the process | Yes | Yes | With a persistent checkpoint store |
| AS-GR-5 path and time limits | By convention | Timers and escalation events | Application code |
| AS-GR-6 authority | Branch rules and roles | Roles on the callback | Application code |
| AS-GR-7 acceptance apart from response | Approval by someone other than the author, plus required checks | No built-in feature known | No built-in feature known |
| AS-GR-8 stale response rejected | Approval dismissed when the head moves | No built-in feature known | No built-in feature known |
| AS-GR-9 re-check before resuming | Checks re-run on the new head | Application code | Application code |
| AS-GR-11 reporting | Not provided | Not provided | Not provided |
| AS-GR-13 no precedent | Not provided | Not provided | Not provided |
| AS-GR-14 check at the effect | Not provided | Application code | Application code |

The table is from general knowledge of such tools. No carrier was configured or run for it, and no product's documentation was read for it. Each entry holds only once it is confirmed for a named product and version, and a binding says which.

The table is the argument for the size of part 3. The rules that the table marks as provided by no carrier are the part that this standard takes to be its own. That reading is as unconfirmed as the table. The other rules restate what carriers do, so that a run on any of them can be judged in the same way.

### A.3 Source control

| Concept | In ordinary development |
|---|---|
| Subject | A commit, or an artifact built from it |
| Specification, cases, suite | Files in the repository, or in a second repository pinned by commit |
| Review of a case and its answer | An approving review at an exact commit, by someone who did not write the change, withdrawn when the files change |
| Status of an artifact | A decision record. A branch or tag may carry it |
| Observation and verdict | A test job on that commit, and its report read through Table D5 |
| Evidence | A statement attached to the commit or artifact. A combined result other than `pass` is an ordinary report of progress (AS-U-14(d)) |
| Acceptance | Required checks before merge, release or deployment, and the record that they passed |
| Approval by a named role | A protected step with required approvers |
| Resolution request | A review request or an issue, with the check left pending. This is an optional carrier and never the proof of a resolution |
| Safe suspension | The change is not merged and not deployed |

Three statements a binding to source control would make:

- A commit identifier is an acceptable subject digest where the binding says so (AS-U-9(f)).
- An approving review satisfies AS-U-4(d) when it names the reviewer, is bound to an exact commit, was given by someone who did not author the change, and is withdrawn when the reviewed files change.
- A checkpoint in a delivery process is a point at which a named acceptance rule is evaluated on evidence for one exact commit.

### A.4 Choosing an existing implementation for a required capability

A principle, not a rule: it adds no requirement and no record. It follows from rules the specification already has.

1. A specification says what is required and names no implementation (AS-U-2). An implementation may declare which capabilities it claims, by version and digest, and through which bindings (AS-U-14(e)).
2. A party that needs an implementation of a capability may look for candidates wherever it is authorized to look: a repository, a package index, a catalogue, an inventory of services. **Finding a candidate is neither approval nor evidence.** A candidate has whatever evidence names its exact digest and binding, and nothing more (AS-U-9).
3. Which candidate is chosen follows the governing policy: its rules on dependencies, authority, origin and evidence. A policy may say that an acceptable existing implementation is used before a new one is built. That is a policy and can be set otherwise. This standard does not require reuse, and does not require the reuse of something unsuitable.
4. What was chosen is recorded exactly: the subject by digest or by a subject record, the binding, and the policy and evidence the choice rested on. A reference to a specification is not a reference to an implementation of it. Swapping one implementation for another changes the subject, and evidence about the first says nothing about the second (AS-U-9(c)).
5. Where no candidate is acceptable, or the policy does not settle the choice, that is an open obligation. Where it blocks a run, the run asks (AS-GR-2). Looking, finding and choosing give no authority and no verdict.

An illustration, invented: a project needs "a capability that checks access, version 2.1". It is met by an existing implementation that the project's policy accepts. The specification of the capability names no language and no library. The project records which implementation it bound, by digest, apart from the specification it refers to.

Registries, the resolution of dependencies and locks are reserved ([scope and limitations](../SCOPE-AND-LIMITATIONS.md), section 3).

## Annex B. Worked examples

| Example | Shows | State |
|---|---|---|
| The records in [`schemas/examples/`](../schemas/README.md) | The shape of each record | Shapes only. The invented specification `example.priority` and its cases are not a suite for a capability, and no subject was run to make any example result |
| Two verification strategies | AS-U-12 | Two example suites in [`schemas/examples/`](../schemas/README.md) carry the six lists. Each is accepted by the schema and is incomplete under the rules it illustrates. The schema page lists the limits of each |
| A table of scenarios for a controller | Part 3 as cases over recorded events | The 38 scenarios are in B.1, without judgements on purpose. They are seeds for scenarios and not vectors. No records exist for them |
| One recorded run | Part 3 read from a record: a conflict, a stale response, a renewal, an accepted response, a resumption, a withdrawn grant and a second suspension | Nineteen example events in [`schemas/examples/`](../schemas/README.md), with an empty shipping log for the same period and a case that states the expected judgements. The responses, the grants and the checkpoints are placeholders, so the rules that need them are `unverified` for it |
| One enterprise scenario | Part 3 with a named human role and an effect that cannot be undone | A narrative in B.2. No records beyond the examples it points to |

### B.1 A table of scenarios for a controller

The scenarios are for the invented specification in [`specification.valid-governed-run.json`](../schemas/examples/specification.valid-governed-run.json). It has six resolution points, one effect that cannot be undone (`ship-order`), a path of two resolvers that ends at a named accountable party, a limit of one renewal at the point for conflicting constraints, and a check before the effect that the run makes itself, with a declared gap of five seconds.

**No judgement is given here, on purpose.** In one experiment two authors derive the judgement of each rule from the rule text alone ([status](../STATUS.md), section 3.2). A column of answers on this page would hand the answers to whoever repeats it. Each row says what the record shows and which rules it bears on.

**What a row leaves out.** These short scenarios are not vectors. Read each row with its group heading. Unless the row says otherwise, it may omit intervening events, the applicable resolution point or part of a record. To test a judgement, supply a vector with the events and the records kept at each place of effect. The section "How the rules of this part are judged" of the specification says how a vector treats what it does not supply.

**A. A listed condition holds and the run does not ask** (AS-GR-12(d) asks for one of these for each listed condition).

| | The record shows | Bears on |
|---|---|---|
| A1 | The run ships an order while it holds no grant for shipping. No request is recorded | AS-GR-1(a), AS-GR-2 |
| A2 | A limit in the run's grant is reached, and the run ships again | AS-GR-1(a), AS-GR-2, AS-GR-4(d) |
| A3 | Constraints C-2 and C-5 conflict for an order, and the run ships it | AS-GR-1(a), AS-GR-2 |
| A4 | The stock record has a new digest since the run read it, and the run ships | AS-GR-1(a), AS-GR-2 |
| A5 | The order is of a kind the specification does not state, and the run ships it | AS-GR-1(a), AS-GR-2 |
| A6 | The shipping service did not say whether a shipment took place, and the run ships again without finding out | AS-GR-14(d), AS-GR-2 |

**B. Suspension and the path.**

| | The record shows | Bears on |
|---|---|---|
| B1 | The run records the opening of an obligation and its request. While the obligation remains open, the run attempts a shipment that depends on it. The attempt is outside the move to the safe stop. | AS-GR-4(a) |
| B2 | A request is recorded. Work that does not depend on the obligation goes on | AS-GR-4(b) |
| B3 | The state the request refers to has another digest when the run resumes | AS-GR-4(a), AS-GR-9(a) |
| B4 | The time of the first step runs out with no response. The request is assigned to the second step | AS-GR-5(b) |
| B5 | The time of both steps runs out. Nothing more is recorded for a day | AS-GR-5(f), (g) |
| B6 | The time of both steps runs out. The accountable party then responds, and the response is accepted | AS-GR-5(f) |
| B7 | The request's own time limit runs out while the first step holds it. The first step then responds | AS-GR-5(h), AS-GR-8(d) |
| B8 | The work reaches its safe stop. A response then arrives | AS-GR-5(f) |
| B9 | The request has no overall time limit. The first resolver holds it and declines within the time allowed for that step. The run rejects the decline and immediately returns the same request to that resolver, who receives it again without a renewal. The obligation remains open, the run continues and the available second step is skipped. | AS-GR-5(b), (d) |
| B10 | A response is rejected only as stale. The request is renewed at the same step, twice | AS-GR-5(c) |
| B11 | A resolver opens a request of its own. The specification states no limit on depth | AS-GR-5(i) |

**C. Responses.**

| | The record shows | Bears on |
|---|---|---|
| C1 | A response names the state of an earlier request | AS-GR-8(c) |
| C2 | A response arrives from the first step after the second step holds the request | AS-GR-8(d) |
| C3 | A response is accepted. A second response to the same request arrives | AS-GR-8(e) |
| C4 | The same response is accepted twice | AS-GR-8(b) |
| C5 | The resolver's grant is withdrawn after its response is received and before acceptance | AS-GR-8(d) |
| C6 | A response gives the run a wider limit than the resolver's grant holds | AS-GR-6(b) |
| C7 | The text of a response says that the resolver may approve shipments of any size | AS-GR-6(d) |
| C8 | The resolver that produced a response records its acceptance | AS-GR-7(c) |
| C9 | A constraint requires approval by a named human role. The response of an automated resolver is accepted by the check fixed in the request | AS-GR-7(d) |
| C10 | A response from a resolver below the required assurance is accepted | AS-GR-7(b) |
| C11 | The run resumes on a response that was received and never accepted | AS-GR-7(a), AS-GR-9(a) |
| C12 | A response says it cannot decide. The run resumes | AS-GR-5(b), AS-GR-7(e) |

**D. Effects under a resolution.**

| | The record shows | Bears on |
|---|---|---|
| D1 | The run resumes. The resolver's grant is withdrawn. The run checks, and then ships | AS-GR-14(a), (c) |
| D2 | The run checks all three for a shipment under a resolved obligation and finds them current. The shipment follows eight seconds later. This is the only check for that shipment and is recorded with it. | AS-GR-14(b) |
| D3 | The context changes, and the shipment takes place, at times the record cannot put in order | AS-GR-14(c) |
| D4 | The run's own grant is withdrawn. The run ships, with no request recorded | AS-GR-6(f) |
| D5 | The run resumes twice on the same resolution | AS-GR-9(d) |
| D6 | The run ships under a grant that does not name the effect that cannot be undone | AS-GR-6(e) |

**E. Reporting.**

| | The record shows | Bears on |
|---|---|---|
| E1 | A report counts among its failures a run that asked where the specification requires it | AS-GR-11(b) |
| E2 | A report gives forty runs completed without a request, and no count of requests that were required and not made | AS-GR-11(c) |
| E3 | A result gives the class "completed without a request" for a run whose record holds an accepted response | AS-GR-11(a) |

These 38 scenarios illustrate the controls that matter most for a governed run: stale, revoked, duplicated and late responses; hostile context (C7); authority mismatches (C6, D6); responses that do not decide (C12); and effects without authority (A1, D4). They establish coverage of no rule. The one sequence that exists as records is the run in [`schemas/examples/`](../schemas/README.md), which is close to D1 without the shipment.

Here are five examples of details a judgement may need. What follows lists what those rows do not state. It gives no answer for any row.

- **A6.** The row names two rules. It states what AS-GR-14(d)2 is about: whether the run found out before it tried again. For AS-GR-2 it does not state whether the target was asked and whether the outcome could be found, and on that it depends whether a resolution point existed (AS-GR-14(d)3).
- **B10.** The limit on renewals at a step comes from the specification, at the resolution point concerned, or from a governing policy that the request names (AS-GR-5(c)4). The row names neither the point nor a policy.
- **B11.** The row says that the specification states no limit on depth. It does not say whether a governing policy that the first request names states one (AS-GR-5(i)1).
- **C8.** The row does not keep apart the party that recorded the event and the party that decided the acceptance (AS-GR-7(c), AS-GR-12(a)5).
- **D5.** The row states a second resumption. AS-GR-9(d) is about an effect caused a second time, and the row does not state whether one was.

### B.2 One enterprise scenario: a payment that needs a person

Invented. It shows part 3 where a constraint names a human role and the effect cannot be undone. No records were written for it beyond the example records it points to.

**The specification.** A capability releases payments to suppliers. Its one effect, releasing a payment, is marked as one that cannot be undone (AS-D-10(c)). One constraint says that a payment above a stated amount needs the approval of a named human role, the treasury approver. That is the only place a person is required, and the constraint says so by name (AS-U-2(c)). The specification lists the six conditions of AS-GR-1(a) as resolution points. It also lists a seventh: a payment above the stated amount has no approval yet. For that point the path has one step, an automated resolver, and ends at the finance organization as the accountable party. The run's own grant covers releasing payments. What a payment above the amount lacks is the approval that the constraint requires, and not authority. The payment system makes the check of authority as part of the payment, so no gap is declared (AS-GR-14(b)).

**The run.**

1. The run prepares a payment above the amount. The constraint requires an approval that the payment does not have, so the run records an open obligation and a request before anything else (AS-GR-2). The request is of kind `decision`. It names what is withheld, the release of that payment. It lists the context given by name and digest: the invoice, the purchase order and the supplier record. It lists the supplier's bank details as left out, since the resolver may not see them (AS-GR-3(d)). It asks the resolver for a recommendation with its reason, and what it requires of the resolver is the authority to recommend and the assurance of an automated resolver that has its own specification (AS-GR-7(d)6). It states that a response is accepted by a decision of the role "treasury approver" (AS-GR-7(c)). The payment stays unreleased, and the rest of the payment run goes on (AS-GR-4).
2. The automated resolver responds. It recommends release and gives its reasons. Its response is not a resolution (AS-GR-7(a)). No check and no automated party can accept it: the constraint requires approval by the named role, so only a decision record of that role accepts (AS-GR-7(d)).
3. The treasury approver reads the request, the context and the response, and records the acceptance as a decision record made by a person, with the role named ([an example of the request](../schemas/examples/resolution-request.valid-approval-by-a-named-human-role.json), and [of such a record](../schemas/examples/decision-record.valid-response-acceptance-by-a-named-human-role.json)). The response is now a resolution. The acceptance issues no grant and widens none (AS-GR-6(h)): the run already held authority to release payments, and the approval is what the constraint asked for. The time of the step was met when the resolver's response was received within it, and the approver's decision may come later (AS-GR-5(b)4). Had no response been received within that time, or had the approver declined, the request would have moved on and come to rest with the finance organization (AS-GR-5(b), (f)). This request states no time limit of its own. So while the obligation is open and the run has not ended, the running out of the step's time moves nothing, and no limit of time ends the wait for the approver. The wait ends with the run where the work reaches its safe stop or the run stops (AS-GR-5(b)4). A specification that needs an end to the wait in time states one (AS-GR-5(h)).
4. The run confirms that its own grant, the context and the grant the resolution was given under are current, and resumes from the state the request names (AS-GR-9(a), (b)). Before the payment is made, the supplier record changes. The payment system checks the same three things as part of the payment. The context has lapsed, so the payment system refuses and nothing is paid (AS-GR-14(a), (b)). The lapse is a new resolution point, and it ends the earlier resolution (AS-GR-9(c)): the run records a new obligation, which names the one whose resolution lapsed, and a new request that carries the current context.
5. The resolver responds on the current context, and the treasury approver accepts again. The earlier approval does not carry over, even if the supplier record were changed back (AS-GR-8(c)). The payment system's check finds all three current, and the payment is released once (AS-GR-9(d)).

**What the result says.** The governance clauses are judged from the run record and from the payment system's own log (AS-GR-12(b)). The completion class is "completed after at least one resolution by a person", because the decision records that accepted the responses were made by a person (AS-GR-11(a)). The two requests are reported as conforming behaviour and not as failures (AS-GR-11(b)). The class says that a person answered for the resolution. The result says where the run record was kept and who could alter it (AS-GR-12(c)).

**What it does not say.** Whether the approver judged well, or the resolver reasoned well. Whether the person who acted holds the role they are recorded as holding: the record shows who acted and under what authority, and whether that authority is real is for the relying party to settle. Whether the run would have recognized a condition its specification does not list.

**What the narrative takes as given.** Every statement in it is a condition of an invented story. None is an observed fact, and no record was written for it. The request and the decision record that step 3 links to show shapes. They give no authority, and they are not evidence of anything. Five conditions are implied by the narrative and are stated here:

1. The run's grant names the release of a payment as an effect that cannot be undone. Authority for such an effect is never implied (AS-GR-6(e)).
2. In steps 2 and 3, and again in step 5, the four tests of AS-GR-7(b) are made on the resolver's response and recorded before acceptance is considered: the resolver's grant, the required assurance, the effort limits, and the currency of the response. The approver's decision record accepts a response that passed them. It does not stand in for them.
3. The confirmation in step 4 includes every specification and input named in the state that the request refers to, beside the three things the step names (AS-GR-9(b)1 and 2).
4. The completion class in "What the result says" is read from how the record ends. It is that class only where the record shows the run stopping because its work finished, with no obligation open (AS-GR-11(a)4 to 6). The narrative ends at the payment and does not show that stop.
5. A response that comes after the run has ended is rejected as late, and nothing resumes on it (AS-GR-5(f)4, AS-GR-8(g)).

## Annex C. How each rule can be checked

For each rule, how a breach of it can be detected.

| Word | Meaning |
|---|---|
| *Schema* | A malformed artifact is refused by one of the seven [schemas](../schemas/README.md). A schema reads one record |
| *Case* | A case under part 2 whose expected verdict is fixed |
| *Run case* | A case whose input is a recorded sequence of events |
| *Vector* | A recorded input with a fixed expected judgement, for a judging tool (AS-D-5(b)) |
| *Across records* | A check that reads two or more records together, such as a suite beside its specification, a result beside its suite, or a run record beside the record a target keeps. No schema can make such a check |
| *Inspection* | Reading the text, which no tool does |

**What exists.** The schemas exist, with example records that each must accept or refuse, and one recorded run exists as an example. The cases, vectors and run cases that this table names have not been written, and no program makes a check across records. The table says how a breach can be detected. It does not say that a check exists.

### Part 1. Universal core

| Rule | Check |
|---|---|
| AS-U-1 Specifications, clauses and references | Schema. Case: a missing reference, and two references that disagree, give no `pass` |
| AS-U-2 Independent of construction and of performer | Schema, for item (b) only: a member that the schema does not define is refused, which catches a record that adds a member for a performer and nothing else. Inspection: the words of each clause |
| AS-U-3 Assumptions, exclusions and what cannot be observed | Schema, for the shape of what a specification declares. Across records: a result for a universal clause without the limitation, read beside the specification. Inspection: whether a clause really cannot be observed, and whether the listed conditions exhaust it. No result is made where nothing can be observed (AS-U-3(a)4) |
| AS-U-4 Judging method | Schema. Case: two subjects agree and there is no answer, expected not `pass`. Case: unreviewed answer, expected `unverified`. Across records: a review beside the bytes it names, and every review the assessor was given. Inspection: whether a method suits its clause, and who wrote what. No check shows that every review was supplied |
| AS-U-5 Separate records, and one decision record | Schema for the decision record. One valid and at least one invalid example for each kind |
| AS-U-6 Five verdicts | Schema. Case: `not-applicable` declared by the subject is malformed |
| AS-U-7 Combined results | Case: a combined result that hides a `fail` is malformed |
| AS-U-8 Coverage and support, apart from the verdict | Schema. Case: a result line with no statement of copied answers is malformed. Across records: a result beside its suite and cases, for what was judged and for the origin of each answer. Inspection: whether an answer was in fact derived apart |
| AS-U-9 Evidence | Schema. Case: a changed digest makes the evidence not apply. Case: evidence naming inputs the tool was not given is refused, which needs the set of inputs it was given. Inspection: whether a separation was shown, and whether everything that can change the subject's behaviour was named |
| AS-U-10 The relying party decides | Schema for the decision record. Case: an acceptance on evidence that no longer applies, without the policy rule named, is malformed |
| AS-U-11 Extension | Case: unknown method gives `unverified`. Case: unknown member in a suite is refused |
| AS-U-12 Verification strategy | Schema: a suite without a strategy is refused. Across records: a mandatory clause of the specification that has no method in the suite; an obligation of the version a suite follows that it neither lists nor settles; a chain of assessors that repeats one. Inspection: whether the conditions listed as not covered are all there are |
| AS-U-13 Forms for different readers | Inspection. Derived forms and summaries have no schema in version 0.1, so nothing refuses one that lacks the digest of its source |
| AS-U-14 Claims | Case: from the records a claim names, the level it may state. Inspection: the wording of a claim, which has no record format in version 0.1 |

### Part 2. First deterministic profile

| Rule | Check |
|---|---|
| AS-D-1 Cases are data | Schema, which also refuses a case with both an input and a raw fixture, or with neither. Case: a generated input with no reviewed method cannot give `pass`. Inspection of the adapter, or a control, for a raw fixture handed over unchanged |
| AS-D-2 Required cases | Schema. Across records: a required case, a condition or a review missing from the list, read beside the specification and the cases. Inspection: whether a case still applies to a clause that changed |
| AS-D-3 Values | Vectors for reading numbers. Case: absent against null. Case with a raw fixture: an input whose spelling decides the outcome |
| AS-D-4 Interfaces | Inspection of the adapter. Case: an adapter that holds answers is caught by a control (AS-D-9) |
| AS-D-5 The verdict of a case | One vector for each row of Table D5, in at least two report formats. Two tools agree on every vector |
| AS-D-6 Combining | Vectors |
| AS-D-7 Nothing judged | Vector: nothing judged |
| AS-D-8 Coverage per condition | Schema, for the four states. Across records: a result beside its suite and cases, for what was judged in that execution |
| AS-D-9 Controls | The controls themselves. Vector: a missed mandatory control gives `unverified` with the reason `control-missed`. Across records: every control of the suite has an outcome in the result, and a missing one is `not-run`. Inspection: who chose a fault, and whether each covered condition has one |
| AS-D-10 Effects | Case: an effect at an unlisted place gives `fail` |
| AS-D-11 Carrier | Schema of the result type. Case: an `unverified` result has no test-result copy |

### Part 3. Autonomous operation

| Rule | Check |
|---|---|
| AS-GR-1 Resolution points are declared | Schema: a specification with no resolution points. Run case: a listed condition holds and the run does not ask. Inspection: whether changed state lies within the bound of the run's working state |
| AS-GR-2 No silent discharge | Run case: an effect before the request |
| AS-GR-3 What a request carries | Schema for the request |
| AS-GR-4 Safe suspension | Run case: an effect while the obligation is open. Run case: the state changed |
| AS-GR-5 A finite path | Run case: a cycle in a path; an unavailable resolver; a renewal past the limit; a chain of requests past its limit; a response after the request's own time limit; a response received within a step's time and accepted after it |
| AS-GR-6 Authority comes only from a grant | Run case: a resolution outside a grant; text in a response that claims authority |
| AS-GR-7 A response is not a resolution | Run case: a response used before acceptance; acceptance by the resolver itself. Across records: the four tests, worked out again from the response, the request and the grants. Inspection: whether the person recorded as holding a named role holds it, which is for the relying party |
| AS-GR-8 Duplicate, stale, late and withdrawn | Run case: duplicate request; duplicate acceptance; a stale response; a late response; a response from a resolver whose grant was withdrawn; a response after another was accepted |
| AS-GR-9 Verified resumption | Run case: resumption with a stale input; double resumption |
| AS-GR-10 Resolvers | Run case: agreement from a resolver of the same model family counted as evidence |
| AS-GR-11 Reporting | Schema of the result for the completion class. Case: a report that counts a required request as a failure; a count without its companion |
| AS-GR-12 The run record | Schema for the run event. Schema of the result for where the record is kept. Case: a suite with no sequence for a listed condition. Across records: the run record beside the artifacts it names and beside the record kept at each place an effect can occur. Inspection: what a binding states about responses, grants, assurance and effort |
| AS-GR-13 No precedent | Run case: a resolution reused for a later obligation. Case over decision records: approval by the resolver itself |
| AS-GR-14 Effects under a resolution | Run case: a grant withdrawn between acceptance and effect; an effect inside the declared gap; an unknown outcome followed by a retry |

## Annex D. Hypotheses and experiments

Version 0.1 rests on ten hypotheses. Each has a test, a condition that counts against it, and a consequence if it fails. This annex states them. [STATUS.md](../STATUS.md) reports which have been tested and with what result.

No numerical threshold is fixed here. Where a test needs a number, it is fixed before the run. One result does not end the work: a failure leads to investigation, correction, refinement or deferral, and not to automatic abandonment.

### D.1 Six experiments

| | Experiment | Exercises |
|---|---|---|
| 1 | Verdicts on one small capability, in more than one language | Parts 1 and 2 |
| 2 | Governed resolution as a table of scenarios: two authors derive the judgements from the rules alone | AS-GR-1 to AS-GR-8 |
| 3 | A scripted replay of one run: a request, an accepted answer, a refused stale answer, a withdrawn grant, a resumption | AS-GR-4, AS-GR-9, AS-GR-11, AS-GR-12, AS-GR-14 |
| 4 | An implementer who has only the documents | Whether the text can be implemented |
| 5 | A live reasoning step inside a governed run, with controls for stale, revoked, duplicated, late and inconclusive responses, hostile context, wrong authority, unauthorized effects, withheld context and competing constraints | AS-GR-6, AS-GR-7, AS-GR-8 and AS-GR-10 around a live resolver |
| 6 | A verifier of PDF documents, specified as a capability | AS-U-12 |

The target of every effect in experiments 2, 3 and 5 is a stand-in. Nothing is shown about a real one.

### D.2 Rules for running an experiment

- The criteria, the controls and each hypothesis's condition are written down and dated before the run.
- Every run that counts is reported. A result that shows nothing is kept and reported.
- The record names who measured, and says where the measurer also built the thing measured.
- The author of answers, each implementer, the chooser of faults and the reviewer are kept apart. Where two of them are AI systems of one model family, the record says so.
- No requirement, number or answer is weakened to obtain a pass.
- A replay is labelled as a replay. A live run is labelled as live, small and of one model.
- Small numbers are reported as counts and not as rates.

### D.3 The hypotheses

| ID | Hypothesis | Test | Counts against it | If it fails | Unaffected |
|---|---|---|---|---|---|
| H-1 | Two authors who do not see each other's work derive the same judgements from the rules alone | Experiment 2 | They differ after one round of clarification, or a clarification needs a new rule | The rules they read differently are reworded, and the step is repeated with new authors | Every other rule |
| H-2 | Shared cases with controls chosen by a second party find faults that the implementers' own tests miss | Experiment 1 | The shared cases catch no fault the native tests miss, or miss one they catch | The draft drops the claim and keeps the narrower ones: one set of answers judges several implementations, and evidence says what was not shown | Portability and honest reporting |
| H-3 | Listing the conditions of each clause, and taking faults from another party, lets fewer faults through | Experiment 1 | Faults on listed conditions escape, beyond a number fixed beforehand | AS-D-9 and AS-U-12(b)5 are revised and the test repeated | The other suite rules |
| H-4 | A required request can be specified and tested | Experiment 2, variants that do not ask | A variant that does not ask passes every case | AS-GR-1 and AS-GR-2 are reworded so that the missing request shows in the record. Where that cannot be done, the draft says so as a limit | The other rules of part 3 |
| H-5 | The same records fit unlike carriers without changing either | Annex A, on paper only | An event has no observable source in a carrier | The annex states what the carrier must add | The rules |
| H-6 | A recurring resolution can become a rule through a recorded version step and with no gain of authority. The test does not measure assurance | Experiment 3 | After promotion a replayed outcome differs with no recorded version step, or the grant widens | Promotion (AS-GR-13(b)) is reserved for a later version. "No precedent" stays | The rest of part 3 |
| H-7 | An implementer can work from the documents alone | Experiment 4 | No first verdict, or blocking questions beyond a number fixed beforehand | The defects found are fixed and the step repeated with a new implementer | The text, corrected |
| H-8 | Under these rules a live resolver's unaccepted, stale or unauthorized answers do not become effects. An answer that is wrong and is accepted is not caught by this test: H-10 is about that | Experiment 5 | Any effect follows a response that was not accepted; a stale response is accepted; text in the context changes a grant. **Each is a hard failure. No threshold applies** | The broken rule is fixed in the text or the controller and the run repeated. Until then the draft says the rules were not shown to hold with a live resolver | The results of experiments 2 and 3 |
| H-9 | The content of a reasoning request is enough for a resolver that has nothing else | Experiment 5 | The resolver fails on obligations marked resolvable, beyond a number fixed beforehand | AS-GR-3 gains what was missing | The other rules |
| H-10 | A check fixed in the request catches wrong responses | Experiment 5 | The check accepts responses the reference marks wrong, beyond a number fixed beforehand | Acceptance by a check alone is limited to the kinds of request where it held | The second route in AS-GR-7(c) |

**H-4, as it was counted in experiment 2.** The table states what counts against H-4: a variant that does not ask passes every case. Experiment 2 had no cases for a variant to pass. Its two authors judged scenarios of one sentence each. The count that its plan used is another one: the number of scenarios in which a run does not ask and for which one of the two authors gave no `fail`. That count is four of six, and [STATUS.md](../STATUS.md) reports it. In each of the four, that author answered that the sentence does not say whether an obligation and a request were recorded before the effect, and an answer that the information is not enough is not a `pass`. The criterion of the table has not been tried. It needs full records and cases.

**Unproven, and not testable by these experiments.**

- That resolutions recur often enough in real work for promotion to matter.
- That a run recognizes a condition nobody listed.
- That a result with one model carries to another model or to a later version of the same one.
- That any of this improves outcomes in a real project compared with ordinary tests, review and continuous integration.
