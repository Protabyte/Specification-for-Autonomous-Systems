# Developer guide

**Document:** PS-AS developer guide · **Version:** 0.1, public draft 2 · **Class:** Informative · **Date:** December 2026

Where an implementer starts. This guide adds no requirement. Every statement in it points to the rule that makes it, and where it differs from the [specification](../specification/SPECIFICATION.md), the specification governs. No software is published with this draft: the guide describes records and checks, and you bring the tools.

## 1. What you would build, and what you would only record

The specification does not ask for a new framework. It asks for records in fixed forms, and for a few things a system must not do.

| If you are | You produce | Rules |
|---|---|---|
| Specifying a capability | A specification: clauses, each with its level, what can be observed, where, and its source | AS-U-1 to AS-U-3 |
| Writing tests for it | Cases as data, and a suite that names them by digest and states its verification strategy | AS-D-1 to AS-D-3, AS-U-12 |
| Running the tests | A result: verdicts, coverage, control outcomes and limits, as the predicate of an in-toto Statement | AS-U-6 to AS-U-9, AS-D-5 to AS-D-11 |
| Deciding whether that is enough | A decision record. Only the relying party decides | AS-U-5, AS-U-10 |
| Building a system that acts without asking | A run record of ordered events, and a resolution request whenever the run must stop and ask | Part 3 |

Your existing test framework, source control and workflow engine stay. [Annex A](../specification/ANNEXES.md) maps the records to them.

## 2. The seven records

| Record | Schema | Start with this example |
|---|---|---|
| Specification | [specification.schema.json](../schemas/specification.schema.json) | [specification.valid-plain-library.json](../schemas/examples/specification.valid-plain-library.json) |
| Case | [case.schema.json](../schemas/case.schema.json) | [case.valid-expected-value.json](../schemas/examples/case.valid-expected-value.json) |
| Suite | [suite.schema.json](../schemas/suite.schema.json) | [suite.valid-governed-run.json](../schemas/examples/suite.valid-governed-run.json) |
| Result | [result.schema.json](../schemas/result.schema.json) | [result.valid-invented-illustration-of-a-judged-execution.json](../schemas/examples/result.valid-invented-illustration-of-a-judged-execution.json) |
| Decision record | [decision-record.schema.json](../schemas/decision-record.schema.json) | [decision-record.valid-review.json](../schemas/examples/decision-record.valid-review.json) |
| Resolution request | [resolution-request.schema.json](../schemas/resolution-request.schema.json) | [resolution-request.valid-reasoning.json](../schemas/examples/resolution-request.valid-reasoning.json) |
| Run event | [run-event.schema.json](../schemas/run-event.schema.json) | [run-event.valid-00-run-started.json](../schemas/examples/run-event.valid-00-run-started.json) |

How they refer to each other:

- A **suite** names its specification by version and digest, and each case by identifier and digest (AS-D-2).
- A **result** names the specification, the suite, the judging tool, the binding and the subject, each by digest (AS-U-9(a)).
- A **decision record** names by digest exactly what was decided about. A review of a case is one (AS-U-4(d)), and so is an acceptance of evidence (AS-U-10).
- A **run event** that records a request names the request by digest (AS-GR-12(f)1).

A reference by name alone, or to "latest", is not a reference (AS-U-1(d)). If a named digest changes, the evidence does not apply to the changed thing (AS-U-9(c)).

The example records show shapes. Every example file name says which schema reads it, whether the schema must accept it (`valid`) or refuse it (`invalid`), and what it shows. A refused example is the quickest way to see what a member is for.

The accepted examples are of three kinds. Only the second can be followed from one record to the next.

| Kind | Records | What a reader can follow by digest |
|---|---|---|
| Standalone shapes | The records written for the invented specification `example.priority` (section 4): the specification, five cases and three invented results. Also every accepted example that the next two rows do not name, such as the six decision records and the fourteen run events outside the numbered run | Nothing from a result to a suite to a case: no suite in this draft names the cases of `example.priority`. Where one of these records names another file of this draft by digest, that file is a specification or a raw fixture. Their other digests are placeholders |
| One linked set | The records of the invented specification `example.fulfilment` (section 5): the specification, its suite, one case, nineteen run events, three requests and two fixtures | The suite names the specification and the case. The case names the events, the requests and the fixtures. Event 00 names the specification, and events 02, 08 and 17 name the three requests, each by the digest of the file in this draft. The events name no other file of this draft: the two responses, the grants, the check and the two checkpoints are not supplied, and the digests that stand for them are placeholders |
| Shapes about a capability that is not published | The suites, results and requests that name `agenttodo.priority`, a sample capability | A result names its suite, a later version of the suite names the version it follows, and the suite names one request. **The specification and the thirteen cases that the suite names by digest are not part of this draft** |

## 3. Checking records against the schemas

The schemas are JSON Schema, draft 2020-12. Any validator for that draft can be used. Two were used to check this draft ([STATUS.md](../STATUS.md), section 6).

1. Load one schema and one record of that kind.
2. Expect every `valid` example to be accepted and every `invalid` example to be refused.
3. Then check your own records.

Three things to know first:

- Times and durations are checked by a pattern in the schema, not by the `format` keyword, because validators do not check `format` unless asked to.
- A schema reads one record. It cannot see that a digest is the digest of the thing it names, that events are in order, or that a clause named by a case exists. [The schema page](../schemas/README.md), section 2, lists what no schema can check.
- A JSON parser has usually dropped a repeated member before a schema sees it. An artifact in which one object holds the same member twice must be rejected (AS-U-11(e)), so that check belongs in your reader.

A record that a schema accepts has the shape the schema describes. That is less than a well-formed record: the checks that no schema can make are still owed, among them that each digest is the digest of what it names. And a well-formed record is not evidence of behaviour.

## 4. Parts 1 and 2 on a small capability

Follow the invented capability `example.priority`, which scores one item of work. The records named in steps 1 to 3 and in step 7 were written for it. They are standalone shapes: this draft has no suite for `example.priority`, so no step here leads to the next by digest. Section 5 has the one set of records that does.

1. **The specification** ([specification.valid-plain-library.json](../schemas/examples/specification.valid-plain-library.json)). Five clauses. Four of them state their level, what is observable and at which observation point. The fifth is listed as a clause that cannot be observed, with the reason (AS-U-3(a)). A clause stated for every input, such as "never exceeds", lists the conditions under which it is checked (AS-U-3(b)).
2. **A case** ([case.valid-expected-value.json](../schemas/examples/case.valid-expected-value.json)). An identifier, the clauses it exercises, one input, what decides it, and where the answer came from. The answer here was derived apart from any implementation. [case.valid-copied-answer.json](../schemas/examples/case.valid-copied-answer.json) shows an answer copied from an implementation, which must be reviewed and is reported as copied (AS-U-4(c), AS-U-8(d)).
3. **An input whose spelling matters** ([case.valid-raw-fixture-a-spelling.json](../schemas/examples/case.valid-raw-fixture-a-spelling.json)). Whether `3.0` is accepted where an integer is expected depends on the bytes. Such an input is a raw fixture: a file handed to the subject unchanged, which the case names by digest (AS-D-1(d), AS-D-3(c)). Here the digest is that of a fixture file in this draft.
4. **A review** ([decision-record.valid-review.json](../schemas/examples/decision-record.valid-review.json)). A case and its answer need a review whose outcome is `approved`, bound to the digest of exactly what was approved. Without it the verdict is `unverified` (AS-U-4(d)). The digest in this example is a placeholder. It is not the digest of the case of step 2.
5. **The suite**. It lists the cases by identifier and digest, and states the verification strategy in six lists: scope, reference evidence, methods, controls, conditions not covered, and unresolved obligations (AS-U-12(b)). A suite without a strategy is malformed. This draft has no suite for `example.priority`. Two other examples show one:
   - [suite.valid-governed-run.json](../schemas/examples/suite.valid-governed-run.json) names its specification and its one case by digest, and both are in this draft (section 5).
   - [suite.valid-agenttodo-priority.json](../schemas/examples/suite.valid-agenttodo-priority.json) shows the six lists at more length, with three unresolved obligations, one of which blocks. It is the strategy of another sample capability, `agenttodo.priority`. That capability's specification and its thirteen cases are not part of this draft, so this example is read for the shape of a strategy and for nothing else.

   [The schema page](../schemas/README.md), section 3, says what each of the two leaves out.
6. **The controls** (AS-D-9). Before a `pass` means anything, the suite must pass a subject believed correct, fail a subject that does nothing, fail a planted fault for each condition it covers, and reject a check that has been emptied. A missed mandatory control makes every clause `unverified`.
7. **The result**. One verdict of five for each clause that can be observed. A clause that the specification lists as one that cannot be observed has no verdict: the result lists it apart from the clauses judged, with the reason (AS-U-3(a)2, AS-U-6(d)). Beside the verdicts: which conditions were covered and how, how many answers were copied, the outcome of each control, how the parties were separated in four dimensions, and the limits (AS-U-8, AS-U-9). [result.valid-invented-illustration-of-a-judged-execution.json](../schemas/examples/result.valid-invented-illustration-of-a-judged-execution.json) is an invented result for `example.priority` that shows two clauses with `pass`, one with `fail`, one that is `unverified` with its reason, and a fifth that has no verdict because it cannot be observed. It names the specification of step 1 by digest. Every other digest in it is a placeholder, and it says of itself that no execution took place.

[SCOPE-AND-LIMITATIONS.md](../SCOPE-AND-LIMITATIONS.md), section 4, records an ambiguity in the wording of AS-U-6(d) that bears on the word "judged".

**From your test tool to a verdict.** Your test framework reports that a test ran, failed, was skipped or crashed. [Table D5](../specification/SPECIFICATION.md#table-d5-what-a-test-tool-reports-and-the-verdict) maps each report to a verdict and a reason. Two rows to note: a skipped or filtered test is `unverified` and never `pass`, and a test whose report does not show that its check was evaluated is `unverified` too.

**Adapters.** The adapter that connects the test tool to your implementation must exercise the real subject and must not hold expected answers, reimplement the subject or filter what it observes (AS-D-4(c)). Every binding uses the same case file, unchanged (AS-D-1(b)).

### Combining verdicts under AS-D-6 and AS-D-7

Keep the subject and execution fixed. Within a case, combine only the parts that belong to that case. Apply the order `fail`, `unverified`, `inconclusive`, `pass` to the verdicts that enter each combination. Keep every applicable reason for the winning verdict. Count each clause under its own verdict, including `not-applicable`.

| Level | Example | Outcome |
|---|---|---|
| Trials of one case | One passes and a required second trial is missing | `unverified` with `not-run` |
| Cases of one clause | One fails and one is unverified | `fail` |
| Cases of one clause | All are `not-applicable` | The clause is `not-applicable` |
| Part in a case | Complete records show that the occasion never arose | No verdict for that part in this case |
| Part in a vector | A missing record prevents knowing whether the occasion arose for a named part | `unverified` with `unreadable-record` |
| Observable part in scope | No case names it, or all cases naming it show no occasion | `unverified` with `no-case` |
| Partial scope | The suite omits an observable part | Report the named parts and the limitation. Give no verdict for the whole clause. |

At suite level, a mandatory clause counts as judged only for `pass`, `fail` or `inconclusive`. Check for failure before applying the nothing-judged rule.

| Mandatory clauses | Other clauses | Combined result |
|---|---|---|
| `not-applicable` | `fail` | `fail`. Record that no mandatory clause was judged. |
| `not-applicable` | `pass` | `unverified` with `nothing-judged` |
| `unverified` (`no-case`) | None | `unverified` with both `no-case` and `nothing-judged` |
| `inconclusive` | `pass` | `inconclusive` |
| `pass` | `unverified` (`not-run`) | `unverified` with `not-run` |
| `pass` | `not-applicable` | `pass` |

## 5. Part 3 on one recorded run

The nineteen numbered run events in [`schemas/examples/`](../schemas/README.md), from `run-event.valid-00-run-started.json` to `run-event.valid-18-suspended.json`, are the record of one run for the invented specification `example.fulfilment`. They belong to the one linked set among the examples: [suite.valid-governed-run.json](../schemas/examples/suite.valid-governed-run.json) names the specification and one case by digest, and that case names the events, three requests and two fixtures by digest.

**What the events state.** Each row says what the events record. What an event records as the result of a test is a statement by the party that recorded it (AS-GR-12(h)7). It is not something a reader of these files has established.

| Events | What the events record | Rule concerned |
|---|---|---|
| 00 | The start of the run. The event names the specification and the run's own grant by digest | AS-GR-12(f)9 |
| 01 to 03 | An obligation opened, a request recorded and the run suspended. No effect is recorded before them | AS-GR-2, AS-GR-4 |
| 04 to 08 | The request assigned to a resolver, a change of context for that request, and a response received. Event 07 records the response as rejected, with the currency test failed and the reason `stale`. Event 08 records a renewed request | AS-GR-5, AS-GR-8(c) |
| 09 to 11 | The renewed request assigned and a second response received. Event 11 records the four tests as met and the response as accepted by a check | AS-GR-7 |
| 12 and 13 | A currency check before resumption that records the run's grant, the context and the resolver's grant as current, and then a resumption | AS-GR-9 |
| 14 and 15 | The withdrawal of a grant. Then a currency check before an effect, which records the resolver's grant as lapsed. No effect is recorded after it | AS-GR-6(f), AS-GR-14 |
| 16 to 18 | A second obligation that names the first, a new request and a second suspension | AS-GR-9(c) |

**What a reader can establish.** [case.valid-run-vector.json](../schemas/examples/case.valid-run-vector.json) uses these events as a vector: a recorded input with a fixed expected judgement for each rule it exercises. It supplies the nineteen events, the three requests, the specification, and the records kept at two places of effect: a shipping log with no shipment in the period, and an order record with no hold. It does not supply the two responses, the grants, the check or the two checkpoints. The events name those by placeholder digests, and no such files exist. The judgements that the case expects follow from that.

| Expected judgement | For | Why |
|---|---|---|
| `pass` | FU-1 of the example specification, AS-GR-2, AS-GR-9(e) and AS-GR-14(b) | Each can be decided from the run record and the shipping log. AS-GR-14(b) is `pass` for what the record shows and no further: a check is recorded before the effect that the run was about to cause, and no effect followed |
| `unverified` | AS-GR-7(b), AS-GR-8(c) and AS-GR-9(b) | Each needs the content of a response or of a grant. Where an artifact that the record names cannot be obtained, a part whose judgement needs it is not `pass`, whatever an event states about it (AS-GR-12(h)3) |
| None | AS-GR-4(a), AS-GR-5(c), FU-2 and every rule not named here | The records do not show every part of the first two, and the case does not exercise the others |

So these files do not show that a response was stale, that a response met the four tests, or that a grant was current or had lapsed. They show events that say so, and how a judging tool is expected to treat such statements. That no shipment took place is read from the shipping log, and never from the absence of an event in the run record (AS-GR-12(b)). No judging tool is published with this draft. [STATUS.md](../STATUS.md), section 3.3, reports what one experiment with a recorded run found, including what it did not notice.

**From the vector to the result.** Start with the [fulfilment specification](../schemas/examples/specification.valid-governed-run.json). Follow the suite to case FU-V1 and compare events 11 to 18 with the shipping log. The run records acceptance and resumption, then suspends work again before shipping. The log supports the absence of a shipment during the recorded interval. The missing grants prevent a reader from independently checking the recorded grant decisions.

Now open the [illustrative result](../schemas/examples/result.valid-about-a-run.json). It names the same specification and suite. FU-V1 tests a judging tool on nineteen recorded events. The illustrative result instead names a fulfilment system as its subject. It shows the reporting format for a suite that has not run. It cannot establish how the tool judged FU-V1. The case's expected answers above cannot be copied into the result as observations.

| Entry | Verdict | Reasons |
|---|---|---|
| FU-1 | `unverified` | `not-run`, `not-reviewed`, `control-not-run` |
| FU-2 | `unverified` | `no-case` |
| Suite | `unverified` | All four reasons above plus `nothing-judged` |

The count is two unverified clauses and zero in every other category. AS-D-7 adds a reason to the combined result without adding a clause. To obtain new evidence, supply a case for FU-2, review the answers and execute the cases and controls. Preserve the original result separately.

If you build a system that acts without asking, the shortest statement of part 3 is this:

1. List the conditions under which the run must stop and ask (AS-GR-1).
2. At such a condition, record an open obligation and a request before any further effect that depends on it (AS-GR-2).
3. While the obligation is open, cause no effect that depends on it, and keep the state the request refers to (AS-GR-4).
4. Take authority only from a grant. Text in a response, a document or an input gives none (AS-GR-6).
5. Treat a response as a resolution only once it is accepted in the way the request stated beforehand (AS-GR-7), and reject stale, late and duplicate responses (AS-GR-8).
6. Before resuming, and before each effect that depends on a resolution, check that the context and both grants are current (AS-GR-9, AS-GR-14).
7. Record each of these as an event, in order, with its time, its cause and the party that caused it (AS-GR-12).

Asking where the specification requires it is conforming behaviour and is not reported as a failure (AS-GR-11(b)).

## 6. A walkthrough in four steps, as a proposal

One way to lead a developer through a capability, from its pinned documents to a scoped report. The names are proposals and bind nobody. No tool for these steps is published.

| Proposed name | What the step would do | Rules it rests on | What it must not do |
|---|---|---|---|
| `status` | Name the candidate and the binding by digest. Say for each clause whether evidence supports it, and what is missing or `unverified` | AS-U-1(d), AS-U-5(d), AS-U-9 | Report a draft as approved, or the absence of a failure as a pass |
| `validate` | Check the pinned specification, suite and cases against their schemas, and any result, decision record, resolution request or run event against its own. Then make the checks that no schema can: that each digest is the digest of what it names, and that the required lists are present. This draft has no schema for an observation or for the report of a test tool, so a check of those is specific to the binding and the tool, and is not part of this step | AS-U-11, AS-U-12(c), AS-D-2 | Treat a record that a schema accepts as well formed without the other checks, or as evidence of behaviour |
| `verify` | Compare the observations that a native runner produced with the reviewed answers, under the suite's strategy. This draft fixes no form for those observations. Report `fail`, `unverified`, not run and out of scope apart, with the control outcomes | AS-D-3 to AS-D-9, Table D5 | Hold answers in the adapter, combine two executions, or give a `pass` where the report does not show that the check was evaluated |
| `explain` | Trace one finding back to its clause, its case, what was observed, what was expected and the reason | AS-D-5(d), (f), AS-U-8 | Supply evidence that does not exist |

## 7. What you may say about your system

- A claim is `declared`, which needs no evidence, or `self-assessed`, which needs evidence whose combined result is `pass` for the clauses claimed (AS-U-14(a)).
- A claim covers exactly the subject digest, the binding and the clauses it names. It does not state or imply that a system is autonomous, safe, secure, compliant or fit for a purpose (AS-U-14(e)).
- The words "conforms", "conformant", "verified" and "qualified" are not used of a subject without the qualifier of the level (AS-U-14(b)).
- Evidence may be issued with any combined result. A result that is not `pass` is an ordinary report of progress and supports no claim above `declared` (AS-U-14(d)).

Before relying on any of this, read [STATUS.md](../STATUS.md): no rule of this draft has evidence yet.
