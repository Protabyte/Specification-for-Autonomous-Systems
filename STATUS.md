# Status

**Document:** PS-AS status · **Version:** 0.1, public draft 2 · **Class:** Informative · **Date:** December 2026

The publication status of the [specification](specification/SPECIFICATION.md), what has been tried, and what has not been shown. This page reports experimental results. It states no requirement and supports no claim.

## 1. Publication status

| | |
|---|---|
| Version | 0.1, public draft 2 |
| Maturity | Experimental draft, published for review |
| Normative documents | The specification, the terminology, the [schema page](schemas/README.md) and the seven schemas |
| Stability | Rule identifiers are never reused or renumbered. Text and schemas may change in a later draft |
| Evidence | None for any rule (section 2) |
| Review | By the publisher and by AI systems working for it. None from outside (section 5) |
| Software | The [CLI prerelease](https://github.com/Protabyte/Protabyte-CLI/releases/tag/0.1.0rc2) is published separately. Its schema commands require public draft 2 with 0.1.0rc2 and public draft 1 with 0.1.0rc1. See [README.md](README.md) for both snapshots. |
| Conformance | No suite is qualified and no assessor is named. The claim level `independently qualified` cannot be reached under version 0.1 (AS-U-14(a)4) |

## 2. What holds for the rules today

**Every rule of the specification is `unverified`:** there is no current basis to judge it (AS-U-6). No subject has been run against the published text, and no rule has a demonstration. The original experiments and the follow-up readings in section 3 concern earlier drafts and are evidence for no rule.

Under this draft a claim about a subject is `declared` or `self-assessed`, in the wording of its level (AS-U-14). The words "conforms", "conformant", "verified" and "qualified" are not used of a subject without that qualifier. A claim that relies on this specification names the draft it relied on.

## 3. Experimental results

Six experiments are planned, and [annex D](specification/ANNEXES.md) lists them with the hypotheses they test. **Three have been made.** They are reported here with their limits, including where the result counts against the draft. None is evidence for a rule, and none qualifies anything.

Four limits hold for the original three experiments.

1. **An earlier draft.** Each experiment was made in December 2026 with a private draft that came before this text. The text was corrected afterwards, in part because of these results. The later reading of the public scenarios is reported separately in section 3.2.
2. **One organization.** Every party was an AI system working for the publisher: the writers and the reviewers of cases and answers, the implementers, the choosers of planted faults, the authors of judging tools, and those who ran and measured. In the terms of AS-U-9(d), organization is not separated.
3. **Model family.** Most of those AI systems share one model family. Agreement among them is not evidence (AS-U-4(c), AS-GR-10(d)).
4. **Small numbers.** Results are given as counts and not as rates.

### 3.1 Experiment 1: one small capability in three languages

A sample capability that computes a priority score was specified in five clauses, PR-1 to PR-5. Cases were written with answers reviewed under AS-U-4(d). Three implementations were written from the specification, in Go, Python and C#. A suite whose controls include 31 planted faults (AS-D-9) was run against each implementation through the same case files, three times.

| Run | Cases | Reviewed answers that each implementation gave | Planted faults caught | Result for each binding |
|---|---|---|---|---|
| 1 | 55 | 55 of 55 | 30 of 31 | Every clause `unverified`: a mandatory control was missed (AS-U-12(b)4) |
| 2 | 59 | 59 of 59 | 30 of 31, the same fault missed | The same |
| 3 | 60 | 60 of 60 | 31 of 31 | PR-1 to PR-4 `pass`. PR-5 `unverified` with the reason `no-case`. Combined result `unverified` |

**What it shows.** One judging tool written from the text could apply the rules of parts 1 and 2 to one capability, for three implementations, from one set of case files.

**What it does not show.**

- **Hypothesis H-3 is not met.** The limit fixed beforehand was that no planted fault is missed. One of 31 was missed in each binding, on a condition that the suite listed as covered. It was caught only in the third run, by a case that was written with knowledge of what that fault changes. Such a case is an informed case (AS-D-9(d)3), and a fault caught only by informed cases says little about faults that nobody has thought of.
- **No combined `pass`.** PR-5 relates the scores of two inputs. The first deterministic profile decides a case from one observation, so such a clause has no case (AS-D-1(a)4) and stays `unverified`. Under version 0.1 the combined result for this capability cannot be `pass`, whatever is run.
- Nothing about an input outside the cases. Hypothesis H-2 was not tested: the implementers wrote no tests of their own to compare with.

**What changed in the text afterwards.** The parts of AS-D-9 on informed cases, and the present wording of AS-U-12(b)5, were written after this experiment. They have not been tested.

### 3.2 Experiment 2: two authors judge the same scenarios

Two authors who did not see each other's work each judged the earlier versions of the scenarios in [annex B.1](specification/ANNEXES.md) against the rules of part 3, from the rule text alone.

**Result.** 31 of 52 pairs of judgements agree after one round of clarification. Before it, 29 agreed. In 20 of the 21 pairs that differ, one author answered that the scenario does not say enough to tell.

**What it does not show.**

- **Hypothesis H-1 is not met.** H-1 predicts that two authors independently reach the same judgements. Annex D lists disagreement after one round of clarification as a reason to reject H-1. The authors still disagreed on 21 of 52 pairs.
- **Four of six scenarios were counted against hypothesis H-4, by a count that is not the criterion annex D states.** Annex D says what counts against H-4: a variant that does not ask passes every case. This experiment had no cases that a variant could pass. Two authors judged scenarios of one sentence each. The count that the plan of the experiment used is the number of scenarios in which a run does not ask and for which one of the two authors gave no `fail`. That number is four of six, and it stands as counted. In each of the four, the author who gave no `fail` answered that the sentence does not say whether an obligation and a request were recorded before the effect. An answer that the information is not enough is not a `pass`. So the four show that one-sentence scenarios leave open what a judgement needs. They do not show a variant that does not ask passing a case. Where a scenario states what was recorded, the two authors agree, and annex B.1 says what five of the scenarios leave out. **The criterion of annex D itself has not been tried:** it needs full records and cases, and none have been judged for H-4.
- Agreement between two authors does not show that an answer is right.

**What changed in the text afterwards.** The section "How the rules of this part are judged" explains how to treat missing records. The original experiment did not test the revision.

**Follow-up on public draft 1, before the changes to B1, B9 and D2.** Two AI reviewers of the same model family worked in separate contexts under the publisher's direction. They read the public scenarios with the notes in annex B.1 and a common set of instructions. They agreed on all 52 labels before and after one clarification. After clarification, 27 agreements meant that the scenario gave too little detail for a formal judgement. That answer is a study label and is not a sixth verdict. The other answers were 17 failures, seven passes and one inconclusive judgement. Both reviewers changed the same three answers from failure to insufficient detail. Draft 2 clarifies those scenarios.

Separately, the same two reviewers agreed on four invented records for AS-GR-9(b)3, the requirement to record a check before resumption. The designer chose the variations and predicted the answers. This small exercise did not test whether the check itself was correct. Neither exercise establishes H-1. The instructions and notes guided the readers, the inputs have not been shown equivalent to the earlier experiment and agreement does not establish correctness.

### 3.3 Experiment 3: a scripted replay of one recorded run

A judging tool was written from the rule text and run over recorded material for which 35 judgements had been reviewed. The material held seven planted failures.

**Result.** In the replay the tool agreed with 9 of the 35 reviewed judgements. After one correction to what its author had been given, a repeat agreed with 31 of 35.

**What it does not show.**

- The repeat followed a known result, and the correction had no separate review before the repeat was made. The first replay stands as the result.
- One of seven planted failures was not noticed by the tool.
- The difference that is left after the repeat is on AS-GR-8(c). An examination after the fact found the main cause in the tool, with the rule text of the earlier draft contributing. The tool's `pass` for that item is evidence of nothing.
- **Hypothesis H-6 was not tested.** The recorded run holds no step by which a resolution becomes a rule.

### 3.4 Experiments not made

| Experiment | State |
|---|---|
| 4. An implementer who has only the documents | Not started. Nothing shows that the text can be implemented by someone new to it |
| 5. A live reasoning step inside a governed run | Not started. Nothing has been shown about a live AI system |
| 6. A verifier of PDF documents, specified as a capability | A design only. The draft has not been reviewed, and nothing was run |

## 4. The hypotheses

[Annex D](specification/ANNEXES.md) states each hypothesis, its test and what counts against it.

| | Hypothesis, in short | State |
|---|---|---|
| H-1 | Two authors derive the same judgements from the rules alone | **Not met** (3.2) |
| H-2 | Shared cases with controls chosen by a second party find faults that the implementers' own tests miss | Not tested |
| H-3 | Listing the conditions of each clause, and taking faults from another party, lets fewer faults through | **Not met**: 30 of 31 (3.1) |
| H-4 | A required request can be specified and tested | Four of six scenarios were counted against it, by a count that differs from the criterion of annex D. The criterion itself has not been tried on full records (3.2) |
| H-5 | The same records fit unlike carriers without changing either | On paper only. Annex A is unconfirmed against any product |
| H-6 | A recurring resolution can become a rule through a recorded version step, with no gain of authority | Not tested |
| H-7 | An implementer can work from the documents alone | Not tested |
| H-8 | A live resolver's unaccepted, stale or unauthorized answers do not become effects | Not tested |
| H-9 | The content of a reasoning request is enough for a resolver that has nothing else | Not tested |
| H-10 | A check fixed in the request catches wrong responses | Not tested |

A hypothesis that is not met is not withdrawn by that. Annex D says what follows from each failure: the rules concerned are revised and the test is repeated with parties new to it.

## 5. Who has read the text

| Reader | What it is, and what it is not |
|---|---|
| AI systems that wrote none of the text under review, among them systems of a second vendor | Several readings for contradictions, gaps and wording that stops an implementer. Each finding was answered, and the corrections are in this text. A system of a second vendor reviewed the files of public draft 1 before publication. It raised four findings, on the guide, the schema page, this page and the example records, and one ambiguity in the rule text. Each finding is answered in these files, and the ambiguity is recorded as a known limit ([SCOPE-AND-LIMITATIONS.md](SCOPE-AND-LIMITATIONS.md), section 4). These are readings under the publisher's direction. They are not an outside review, and agreement among them is not evidence |
| The publisher | Directs the work and decides whether to publish each draft |
| A person or an organization outside the publisher | **None** |

## 6. Schemas and example records

The seven schemas and their example records were checked on 29 December 2026 (UTC), on one machine, with two validators.

| Validator | Version | Result |
|---|---|---|
| python-jsonschema, `Draft202012Validator` | 4.26.0 | Each schema is a valid 2020-12 schema. 69 of 69 example records accepted, 124 of 124 refused |
| Ajv, 2020-12 build, no strict checks | 8.20.0 | The same |
| Ajv, every strict check except `strictRequired` | 8.20.0 | The same |

That shows that the schemas accept and refuse these records as intended. It does not show that the schemas say everything the rules say, and it is not evidence for any rule. No subject was run to make an example record. [schemas/README.md](schemas/README.md) says what a schema cannot check and what the example records leave out.

## 7. What this draft does not show

- That a team that has not seen this work can implement the rules from the text.
- That the rules of part 3 hold around a live AI system. They are written to be judged from records, and no record of a live system exists.
- That an AI system's reasoning is good. The draft judges the governance of a run and not the reasoning inside it.
- That a run recognizes a condition its specification does not list (AS-GR-12(d)).
- That the target of an effect can check authority as part of the effect. Where it cannot, AS-GR-14(b) leaves a declared gap.
- That evidence about a hosted model is worth anything outside the period it was observed in (AS-U-9(g), experimental).
- Anything about safety, security, compliance or fitness for a purpose.

[SCOPE-AND-LIMITATIONS.md](SCOPE-AND-LIMITATIONS.md) lists what version 0.1 leaves out and what is reserved.
