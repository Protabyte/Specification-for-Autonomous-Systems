# Schemas

**Document:** PS-AS schemas · **Version:** 0.1, public draft 1 · **Class:** Normative · **Date:** December 2026

The seven schemas of the [specification](../specification/SPECIFICATION.md). They are JSON Schema, draft 2020-12. Their conventions are identifiers, semantic versions, `sha256:` digests, and refusal of members a schema does not define. The result schema is the exception to the last: a reader of evidence ignores what it does not recognize (AS-U-11(c)).

Where a schema and a rule disagree, the rule governs and the schema has a defect.

| Schema | Implements | `format` |
|---|---|---|
| [specification.schema.json](specification.schema.json) | AS-U-1, AS-U-3, AS-U-6(b), AS-D-4(a), AS-D-10(c), AS-GR-1, AS-GR-5(a), (c), (e), (f), (i), AS-GR-14(b) | `ps-as/specification/0.1` |
| [case.schema.json](case.schema.json) | AS-D-1(a); the part of AS-U-8(d) a case can state | `ps-as/case/0.1` |
| [suite.schema.json](suite.schema.json) | AS-U-12, the six lists of the verification strategy and the obligations a version settles; AS-U-4(a), (b); AS-U-7(a); AS-D-1(c); AS-D-2; AS-D-3; AS-D-5(c); AS-D-9(a) to (d) | `ps-as/suite/0.1` |
| [result.schema.json](result.schema.json) | AS-D-11(a), an in-toto Statement; in its predicate AS-U-3(a), AS-U-6 to AS-U-9, AS-D-5(c) to (f), AS-D-7(b), AS-D-8, AS-D-9(e), AS-GR-11(a), AS-GR-12(c) | Predicate type `urn:protabyte:specification:release:0.1:result` |
| [decision-record.schema.json](decision-record.schema.json) | AS-U-5(b) to (d) and its table; AS-U-4(d); AS-U-10(b), (d), (e); AS-GR-7(c), (d) | `ps-as/decision-record/0.1` |
| [resolution-request.schema.json](resolution-request.schema.json) | AS-GR-3; AS-GR-5(c); AS-GR-7(c) | `ps-as/resolution-request/0.1` |
| [run-event.schema.json](run-event.schema.json) | AS-GR-12 and its list of minimum events; the reasons of AS-GR-5(b), AS-GR-7 and AS-GR-8; AS-GR-6(h); AS-GR-9(c) | `ps-as/run-event/0.1` |

Each schema is named by its `$id`:

| Schema | `$id` |
|---|---|
| [specification.schema.json](specification.schema.json) | `urn:protabyte:specification:release:0.1:schema:specification` |
| [case.schema.json](case.schema.json) | `urn:protabyte:specification:release:0.1:schema:case` |
| [suite.schema.json](suite.schema.json) | `urn:protabyte:specification:release:0.1:schema:suite` |
| [result.schema.json](result.schema.json) | `urn:protabyte:specification:release:0.1:schema:result` |
| [decision-record.schema.json](decision-record.schema.json) | `urn:protabyte:specification:release:0.1:schema:decision-record:0.1` |
| [resolution-request.schema.json](resolution-request.schema.json) | `urn:protabyte:specification:release:0.1:schema:resolution-request:0.1` |
| [run-event.schema.json](run-event.schema.json) | `urn:protabyte:specification:release:0.1:schema:run-event:0.1` |

The seven names are not of one form: three end in `:0.1` and four do not. They are `urn:` names and resolve to nothing. Both are known limits of this draft, and the names may change in a later draft.

No schema exists for a response, a grant, a governing policy or a claim. A binding states how a grant is represented (AS-GR-6(g)). A claim is governed by rules of wording (AS-U-14).

## 1. Design choices

Each is a reading of the rule text and is open to challenge.

| # | Choice | Why |
|---|---|---|
| 1 | A decision record has one shape and a `kind` member. The closed list of outcomes depends on the kind | AS-U-5(b) asks for one record for every decision, with the outcome taken from the list of the rule that calls for it |
| 2 | `evidence`, `evidenceMissing`, `evidenceNoLongerApplying` and `tolerates` are allowed only where the kind is `acceptance`. An `accept` names the evidence it relied on. A `reject` or a `defer` names that, or says what was missing | AS-U-10 is the only rule that names them. AS-U-10(b), (e): a decision rests on no evidence that was missing |
| 3 | A tolerated verdict is `fail`, `inconclusive` or `unverified` | AS-U-10(d). A `fail` is a known deviation. The other two are things not known, and the reason says so. `pass` is neither, and `not-applicable` comes only from the specification (AS-U-6(b)) |
| 4 | An approval by a named human role is a response acceptance decided by a person, with the role named. It is not a kind of its own | AS-GR-7(d) says that the record of that role accepts |
| 5 | A request has no member for its own state | The request states table: a state is a name for what the run record shows |
| 6 | A request has no member for money, tokens or compute, and refuses unknown members | AS-GR-3(e). A profile's additions go under `extensions` (AS-U-11) |
| 7 | The state a request refers to is a checkpoint, or a specification with an earlier version of the suite if there was one. A request about a checkpoint names its run and its resolution point. The other kind names neither, and names the item of the strategy instead | AS-GR-3(a)6 and (f). A suite lists a request by digest, so the request cannot name the digest of that same suite |
| 8 | Acceptance is stated as a check, by identifier and digest, or as a decision by one named party or one named role | AS-GR-7(c) |
| 9 | Response requirements, required authority, required assurance and effort limits are four members. The last three are a value or a reference to a policy | AS-GR-3(b) |
| 10 | The event that records a request carries the digest of the request. Later events of the same run record name it by identifier | AS-U-1(d) |
| 11 | A rejection carries one or more reasons from the closed list of ten in AS-GR-12(g). A decline, and a response that says it cannot decide, are rejections with that reason. An acceptance says what each of the four tests of AS-GR-7(b) found, and so does a rejection. The one exception is a rejection as late or as coming after an acceptance, which carries those reasons only and no tests, because none of the four is made (AS-GR-7(b)5) | AS-GR-5(b) and (c) turn on why a response was rejected, so the reason has to be readable by a program |
| 12 | A currency check names the grant the resolution was given under and the run's own grant, and states what it found for the context and for each grant, apart. For each thing the context names it gives the digest expected and the digest found, and leaves the second out where the value could not be read | AS-GR-14(a) names all three, and AS-GR-9(b) checks them before a resumption |
| 13 | An event has no member for a verdict, an expected value or a completion class. A stop gives one of three reasons: finished, safe stop, or other | AS-U-5(a). The completion class of AS-GR-11 is stated in a result and read from the record |
| 14 | Times are checked by a pattern for RFC 3339, and durations by a pattern for ISO 8601, and not by the `format` keyword | Validators do not check `format` unless asked to |
| 15 | A change of context is an event that names the request whose context lapsed | AS-GR-14(c) asks which came first, the lapse or the effect. Without the event the record cannot show it |
| 16 | A specification, a case and a suite have no `status` member | AS-U-5(d): status is given by decision records that name the digest |
| 17 | A specification that lets a run act without asking has an `autonomy` member. Its resolution points each carry one of six named conditions or `other`, and all six must appear | AS-GR-1(a) lists six conditions that every such specification includes. Where the member is absent, AS-GR-1(c) applies |
| 18 | A resolution point carries its path, the accountable party, what happens at the end of the path, and the limits on renewals and on depth. An absent limit means none. A path may have no step | AS-GR-5(a), (c), (e), (f), (i) |
| 19 | Where the run makes the check before an effect, the specification states the gap. Where the target makes it, no gap is stated | AS-GR-14(b) |
| 20 | A clause is either observable, with its observation points, or marked as not observable, with the reason. One marked as not observable has no method and no list of conditions | AS-U-1(b), AS-U-3(a). Whether the mark is right, that is, whether nothing at any named observation point could show a breach, is read by a person |
| 21 | The six lists of the strategy are six required members of the suite. A list may be empty where the rule allows it, and is never absent | AS-U-12(b), (c) |
| 22 | An unresolved obligation that blocks names its request by digest and says what is withheld | AS-U-12(b)6 |
| 23 | A planted fault states who chose it and whether that party wrote any case, and names the fault by digest or says where it is kept. A control of one of the four required kinds cannot be classed supplemental | AS-D-9(b), (d) |
| 24 | The result is the predicate of an in-toto Statement, version 1. The subject digest uses in-toto's form, a map from the name of an algorithm to lowercase hexadecimal digits. It may hold more than one algorithm, and may be a commit identifier where the binding says so. Everywhere else a digest is one string | AS-D-11(a), AS-U-9(f) |
| 25 | The result schema does not refuse members it does not know, at any depth. It refuses three member names in the predicate that would state acceptance: `acceptable`, `accepted` and `acceptance`. A verdict is one of five, and `unverified` must carry its reasons, each from the closed list of AS-D-5(f) or written with the name of the profile that adds it. The Statement has no member for a signature: where one is used, an envelope around the Statement carries it | AS-U-11(c): a reader of evidence ignores what it does not recognize, as the carrier says. AS-U-10(a), AS-U-7(b), AS-U-6(c), AS-D-11(c) |
| 26 | Separation is stated in four dimensions, each required. A dimension stated as separated says whether that was demonstrated or declared | AS-U-9(d) |
| 27 | Where evidence rests on a subject record, the subject of the Statement is that record, named by its digest, and the result must list at least one limitation | AS-U-9(g). in-toto requires a digest for every subject |
| 28 | The context of a request carries three things: the digest of what was handed to the resolver, the list of each thing given by name and digest, and the list of what was left out by name | AS-GR-3(a)5 and (d). AS-GR-8(c) judges staleness from the digests of the things the context names, so the list has to be readable without opening the context |
| 29 | A case gives its input in one of two ways: written in the case, or as a raw fixture named by file name and digest, with a media type if one helps. Never both, and never neither | AS-D-1(a), (d). The fixture is input data. No schema reads it, and it may be malformed in any way |
| 30 | An identifier may end with a lettered item and a numbered part, as in `AS-U-9(a)2` | Section 0 of the specification: a rule, an item and a part can each be cited, including by a case |
| 31 | A method is one of the seven of AS-U-4(a), or a name of the form `profile:method`. A schema accepts the second form and does not know the profile | AS-U-11(b): a method the reader does not know gives `unverified`, and the artifact is not rejected for it |
| 32 | A result names its binding by the digest of the interface description, and the adapter by digest where there is one. It names its issuer, and the one execution it reports | AS-U-9(a), (e), AS-D-4(d), AS-D-5(c) |
| 33 | Coverage has four states. A condition that was judged names the method. One that was not judged names none | AS-U-8(a), AS-D-8. Whether a condition marked as judged was in fact judged cannot be read from the result alone |
| 34 | A result lists the outcome of each control of the suite: caught, missed or not run. The list is required and may be empty only where the suite has no control | AS-D-9(e). That every control of the suite is listed is checked against the suite, not by the schema |
| 35 | The combined result carries the number of clauses with each verdict. Clauses that cannot be observed are listed apart, with no verdict | AS-D-7(b), AS-U-3(a) |
| 36 | A difference names its case, where it lies, and the observation by digest or by where it is kept | AS-D-5(d) |
| 37 | A suite may name the approved review of a case by digest, and lists the obligations it settles, each with the request and what settled it | AS-D-2(a), AS-U-12(b)6 |
| 38 | The event that records a response says what the response itself names: its request, and the state and the context by digest | AS-GR-8(c), AS-GR-12(f)8. Staleness can then be read from the record. That the event repeats the response truly needs the response |
| 39 | An attempt at an effect names the requests of the resolutions it depends on, and the run's own grant. A further attempt at the same effect keeps the identifier and gives its number | AS-GR-12(f)6, 7, AS-GR-14(a), (d) |
| 40 | The start of a run, and the issue of a grant, are events. An obligation opened because a resolution lapsed names the obligation that resolution settled | AS-GR-12(e), AS-GR-6(h), AS-GR-9(c) |
| 41 | The completion class has a seventh value for a record that shows no stop and no suspension | AS-GR-11(a) |
| 42 | A control of the kind `planted-fault` may give the list of informed cases. The list is allowed on no other kind, names each case once, and may be empty. The schema does not require it | AS-D-9(d)3 to 5. A suite written before the member stays valid and states nothing on the point |
| 43 | An entry for a control in a result may state whether a planted fault was caught only by informed cases. The member is allowed only where the outcome is `caught`. The entry stays open to members a reader does not know | AS-D-9(e)6, 7. A schema cannot see whether the control is a planted fault |
| 44 | A request may name governing policies, each by identifier, version and digest, for a limit that no other member carries | AS-GR-5(c)4, (i)1, (i)3. Which request named a policy is read from the requests together |

## 2. What a schema cannot check

A schema reads one record. These are judged from several records, by cases under parts 2 and 3 of the specification:

- that no object holds the same member twice (AS-U-11(e)): a JSON parser has usually dropped one of the two before a schema sees it;
- that a raw fixture reached the subject as the same bytes (AS-D-1(e)), and anything at all about what a fixture holds;
- that events are in order, and that no effect was caused while an obligation it depends on was open;
- that an event which says what a response names, or what a check found, says so truly: that needs the response, the grant and the things checked (AS-GR-12(h));
- that an attempt at an effect lists every resolution it depends on;
- that a named human role is held by a person (AS-GR-7(d));
- that a digest is the digest of the thing it names;
- that a clause named by a case, a suite or a result exists in the specification;
- that every mandatory clause has a method, and every condition without a case is listed;
- that a result lists every control of its suite, that its counts agree with its clauses, and that a condition it marks as judged was judged;
- that the review a suite names is the latest review of those bytes among the reviews that the assessor was given, and approved them (AS-U-4(d)5). No index of reviews is defined, so a later review that was not supplied is not seen;
- which cases a count refers to, where a result gives counts, does not list its cases one by one, and the kept record of the execution is not supplied (AS-U-8(d)4): the counts are then a statement by the issuer. With either record the counts can be reconciled with the cases it names. Neither shows that a case was in fact observed (AS-U-9(e));
- that references form no cycle (AS-U-1(d)4);
- that identifiers differ where AS-U-11(e)4 says they must;
- that the context holds only what the resolver was authorized to see;
- that the limits of a request are no wider than its parent's;
- that the party who accepted a response is not the resolver that produced it;
- that renewals and chains of requests stay within the stated limits;
- that a combined result follows from the verdicts beside it;
- that a suite which is not a first version names the version it follows, and that it lists or settles every obligation of that version (AS-U-12(b)6). The second needs the earlier version at hand, and a suite that names no earlier version cannot be told from a first version by any record;
- that what an event records for the four tests of a response is what the artifacts give (AS-GR-12(h)7);
- that the outcome of a decision was reached under the authority it names;
- that an identifier in a list of informed cases names a case of the suite, and that the list is all the informed cases there are (AS-D-9(d));
- that the mark on a caught fault agrees with what each case did under that fault: a result holds no outcome for each case (AS-D-9(e)6);
- that a governing policy named by a renewal, or by a request that arose from another, was named by the request before it (AS-GR-5(c)4, (i)3).

## 3. Examples

[`examples/`](examples/) holds 193 hand-written records: 69 that a schema must accept and 124 that it must refuse. The file name gives the schema, then `valid` or `invalid`, then what the record shows. Each refused record is made from an accepted one by one change.

| Schema | Accept | Refuse |
|---|---|---|
| Specification | 3: one that lets a run act without asking, the same with a path that has no step, and a plain library | 12 |
| Case | 6: an expected value, a named check, a copied answer, a recorded run as a vector for the judge, and two whose input is a raw fixture | 10 |
| Suite | 5: two that each carry a verification strategy in six lists, a later version that names the version it follows and settles an obligation, and two that give the list of informed cases for a planted fault, one of them empty | 20 |
| Result | 8: one for a plain library, one about a run, one that rests on a subject record, one with members a reader ignores, one whose subject is a commit, an invented illustration of a result after an execution, and two copies of it that state whether a planted fault was caught only by informed cases | 28 |
| Decision record | 6: one for each of the four kinds, a response acceptance by a named human role, and an acceptance deferred because evidence was missing | 13 |
| Resolution request | 8: a reasoning request, its renewal, the request made after its resolution lapsed, a request for authority, a request for approval by a named human role, two found while verifying, and one that names a governing policy | 19 |
| Run event | 33: one sequence of 19 events, numbered, and 14 other events | 22 |

**Three kinds of example.** What a reader can follow from an accepted example depends on which kind it is.

- *Standalone shapes.* Most examples, among them every record written for the invented specification `example.priority`. Each shows the shape of one record. No suite in this draft names the cases of `example.priority`. Where one of these records names another file of this draft by digest, that file is a specification or a raw fixture: three invented results name the specification `example.priority`, and two of its cases name a fixture. Their other digests are placeholders.
- *One linked set.* The records of the invented specification `example.fulfilment`: `specification.valid-governed-run.json`, `suite.valid-governed-run.json`, `case.valid-run-vector.json`, the nineteen numbered run events, three requests and two fixtures. The suite names the specification and the case by digest, and the case names the events, the requests and the fixtures. Each of those digests is the digest of the file as stored here. Among the events, event 00 names the specification and events 02, 08 and 17 name the three requests in the same way. The events name no other file of this draft: the responses, the grants, the check and the checkpoints are not supplied, and the digests that stand for them are placeholders.
- *Shapes about a capability that is not published.* The suites, results and requests that name `agenttodo.priority`, a sample capability that computes a priority score. A result names its suite by digest, a later version of the suite names the version it follows, and the suite names one request. **Its specification and its thirteen cases are not part of this draft.** The digests that name them identify files that a reader of this draft does not have. These records are read for the shape of a suite, a result and a request, and nothing in this draft depends on opening what those digests name.

**Two verification strategies.**

- `suite.valid-agenttodo-priority.json` is a strategy for `agenttodo.priority` version 0.1.0. Its six lists say that two clauses are judged against hand-worked values, that one clause has no case, that one has a method and no case that names its test, and that one needs a method the first deterministic profile does not have. It lists three unresolved obligations. One is a choice that the capability's specification calls provisional. One is a question that the interface description answers and the clause does not. The third blocks: the expected answers for invalid inputs have not been written, and that obligation is the request in `resolution-request.valid-found-while-verifying.json`.
- `suite.valid-governed-run.json` is a strategy for the invented specification `example.fulfilment`, which lets a run act without asking. Its one case is a recorded run, used as a vector for a judging tool.

Each is accepted by the schema, and `valid` in a file name says that and no more. Neither is a suite that could be run and judged as conforming, and the controls of both are a plan. Other example records name these two files by digest. What a reader should know of each:

- *The strategy for the priority capability.*
  1. Its list of reference evidence has no entry for PR-4, which its scope and its methods include. A strategy that covers PR-4 names what the right answer rests on (AS-U-12(b)2). Here that is the text of PR-4, in the capability's specification, which the suite already names by digest.
  2. Its list of conditions not covered has no entry for PR-2. That does not say that PR-2 is covered. The thirteen cases give thirteen scores with their classes, the example does not say which bounds between classes have a case, and a condition that the list leaves out is not covered for that reason (AS-U-12(b)5).
  3. Its controls are incomplete. The faults of K-3 and K-4 are not written, the example records no run of any control, and it lists no planted fault for each condition that a case covers, which a suite's controls must show (AS-D-9(a)1).
  4. It carries the number 0.2.0 and names no version that it follows. It is the first version under its own identifier, and `suite.valid-a-later-version-settles-an-obligation.json` shows a version that follows it.
  5. Its thirteen cases are not in the case format of this draft, so the case schema refuses them, and they are not part of this draft. The example suite names them by digest all the same, and says both among the limits of its method.
  6. It is not the suite of the experiment that [STATUS.md](../STATUS.md) reports for a capability of this kind. That experiment used another version of the capability and cases of its own. Neither is published, and nothing in this example describes them or their results.
- *The strategy for the invented specification.*
  1. Its method says that each rule can be decided from the record alone. That holds only where the record supplies what the rule needs. Its one case does not supply the responses, the grants, the check or the checkpoints, and the case gives `unverified` for the rules that need them.
  2. Its scope names FU-1 and FU-2, and its one case names FU-1 only. No case and no control is about FU-2, the rule that no order is shipped twice, and the method's list of failures names no second shipment. Its list of conditions not covered gives two conditions for FU-2. In fact no condition of FU-2 has a case.
  3. K-1 says that the recorded run "is judged to meet every rule named". Read it as: a judging tool believed correct gives, for that record, the judgements that the case expects, `unverified` among them. It does not say that the run met every rule.
  4. K-2 names a condition that no case has. The faults of K-2 and K-3 are not written, and no control of this suite has been exercised.

**One run.** The numbered run events are the record of one run. In order, they record: the start of a run; an obligation, a request and a suspension; a change of context for the request, a first response rejected with the reason `stale`, and a renewed request; a second response recorded as accepted by a check, a currency check and a resumption; the withdrawal of a grant; a check before an effect that records the resolver's grant as lapsed, with no effect recorded after it; and a second obligation that names the first, a new request and a suspension. What an event records as the result of a test is a statement by the party that recorded it (AS-GR-12(h)7). `case.valid-run-vector.json` names the nineteen events, the three requests, a shipping log with no shipment in the same period, and an order record with no hold. It does not supply the responses, the grants, the check or the checkpoints, which are placeholders. A reader therefore cannot work out again whether a response was stale, whether a response met the four tests, or whether a grant was current. The case expects `unverified` for AS-GR-7(b), AS-GR-8(c) and AS-GR-9(b) for that reason (AS-GR-12(h)3), and `pass` only for what the run record and the shipping log decide.

**Raw fixtures.** [`examples/fixtures/`](examples/fixtures/) holds four files of bytes that example cases name by digest: a text in which a member occurs twice, a text in which a whole number is written `3.0`, an empty shipping log for a stated period, and an order record with no hold on it. The last two are the records kept at two places of effect in the example run. They are input data and not records. No schema reads them, and a reader of artifacts does not reject them (AS-D-1(d)). They show how an input that is malformed on purpose, or whose spelling matters, is handed to a subject unchanged.

**What is real and what is not.** The names are invented. `agenttodo.priority` is the name of a sample capability whose specification and cases are not part of this draft. A digest that names another file in this folder is the SHA-256 of that file's stored bytes. Every other digest is a placeholder, or names a file that is not part of this draft. Only in the linked set described above can a reader follow digests from a suite to its specification and to its case. The times in the example records are invented too. They fall in January and March 2027 and are the times of nothing that took place.

The examples show the shape of records. No subject was run to make them. Five of the eight accepted results have every clause `unverified`, every condition marked as not judged or not covered, and every control marked as not run. The other three are `result.valid-invented-illustration-of-a-judged-execution.json` and two copies of it that state whether a planted fault was caught only by informed cases. The illustration is invented to show what a result looks like after an execution: a `pass`, a `fail` of a SHOULD clause that makes the combined result `fail`, a copied answer reported as copied, a clause with no verdict because it cannot be observed, and the outcome of each control. It says of itself that no execution took place. All eight are evidence of nothing.

The example specification `example.priority` and its cases show shapes too. They are not a suite for a capability, and they do not decide what any real capability does.

## 4. How they were checked

Checked on 29 December 2026 (UTC), on one machine.

| Validator | Version | Result |
|---|---|---|
| python-jsonschema, `Draft202012Validator` | 4.26.0 | Each schema is a valid 2020-12 schema. 69 of 69 accepted, 124 of 124 refused |
| Ajv, 2020-12 build, no strict checks | 8.20.0 | The same |
| Ajv, every strict check except `strictRequired` | 8.20.0 | The same |
| Ajv, every strict check | 8.20.0 | None of the seven compiles. The only complaint is `strictRequired`: a condition requires a member that is defined one level up |

The last row is a matter of style and changes no result. It is left as it is, to keep each condition short.

This shows that the schemas accept and refuse these records as intended. It does not show that the schemas say everything the rules say, and it is not evidence for any rule. The validators are not part of this draft, and no tooling is published with it.

**The result schema and in-toto.** The schema was compared with the public text of the in-toto attestation specification, version 1: the pages on the Statement, the resource descriptor, the digest set, field types and the parsing rules. Those pages were not read in full. Three differences were found and corrected. The schema refused members it did not know, where in-toto has consumers ignore them. It accepted only a `sha256` digest, where in-toto's digest set may hold several algorithms and a commit identifier. It required a name for the subject, which in-toto leaves optional. Two things stay stricter than in-toto on purpose: the predicate is required, and there is at least one subject. One point is not settled by those pages: the predicate type is a `urn:` name. in-toto asks for a URI, registers none, and says a type should resolve to a description that a person can read, which a `urn:` name does not.
