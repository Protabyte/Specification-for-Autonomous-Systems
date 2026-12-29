# Inventory

**Document:** PS-AS inventory · **Version:** 0.1, public draft 2 · **Class:** Record · **Date:** December 2026

Every file of this repository revision: 218 files, counting this page and the manifest. [MANIFEST.sha256](MANIFEST.sha256) gives the SHA-256 digest of each file except itself, in the form that `shasum -a 256 -c` reads. A copy matches this revision where every digest matches and the folder holds no other file.

| Kind | Files |
|---|---|
| Documents | 12 |
| Schemas | 7 |
| Example records | 193 |
| Raw fixtures | 4 |
| This page and the manifest | 2 |

## Documents

| File | Class | Bytes | Contents |
|---|---|---|---|
| `README.md` | Informative | 10525 | Entry point, status, draft downloads and document map |
| `STATUS.md` | Informative | 14057 | Publication status and experimental results |
| `SCOPE-AND-LIMITATIONS.md` | Informative | 14138 | Scope, exclusions, reserved functionality and known limits |
| `LICENSE.md` | Notice | 685 | Notice of the licence |
| `NOTICE.md` | Notice | 2665 | Copyright, attribution, authorship and what the licence does not cover |
| `CONTRIBUTING.md` | Notice | 1482 | How to comment, and change control |
| `specification/SPECIFICATION.md` | Normative | 105906 | The rules: AS-U-1 to AS-U-14, AS-D-1 to AS-D-11, AS-GR-1 to AS-GR-14 |
| `specification/TERMINOLOGY.md` | Normative | 20222 | Terminology and definitions |
| `specification/TERMS.md` | Informative | 9472 | The terms in one line each |
| `specification/ANNEXES.md` | Informative | 39446 | Annexes A to D |
| `guide/DEVELOPER-GUIDE.md` | Informative | 22803 | Where an implementer starts |
| `schemas/README.md` | Normative | 29628 | The schema page |

## Schemas

| File | Class | Bytes | Contents |
|---|---|---|---|
| `schemas/case.schema.json` | Normative | 5149 | Schema of a case |
| `schemas/decision-record.schema.json` | Normative | 9387 | Schema of a decision record |
| `schemas/resolution-request.schema.json` | Normative | 11064 | Schema of a resolution request |
| `schemas/result.schema.json` | Normative | 31560 | Schema of a result |
| `schemas/run-event.schema.json` | Normative | 19469 | Schema of a run event |
| `schemas/specification.schema.json` | Normative | 17980 | Schema of a specification |
| `schemas/suite.schema.json` | Normative | 19617 | Schema of a suite |

## Example records

| File | Class | Bytes | Contents |
|---|---|---|---|
| `schemas/examples/case.invalid-answer-basis-not-stated.json` | Example record | 389 | Refused: answer basis not stated |
| `schemas/examples/case.invalid-both-an-input-and-a-fixture.json` | Example record | 718 | Refused: both an input and a fixture |
| `schemas/examples/case.invalid-copied-answer-with-no-source.json` | Example record | 430 | Refused: copied answer with no source |
| `schemas/examples/case.invalid-expected-verdict-of-acceptance.json` | Example record | 561 | Refused: expected verdict of acceptance |
| `schemas/examples/case.invalid-fixture-without-a-digest.json` | Example record | 529 | Refused: fixture without a digest |
| `schemas/examples/case.invalid-neither-an-input-nor-a-fixture.json` | Example record | 439 | Refused: neither an input nor a fixture |
| `schemas/examples/case.invalid-no-clause.json` | Example record | 525 | Refused: no clause |
| `schemas/examples/case.invalid-nothing-decides-it.json` | Example record | 475 | Refused: nothing decides it |
| `schemas/examples/case.invalid-status-inside-the-artifact.json` | Example record | 563 | Refused: status inside the artifact |
| `schemas/examples/case.invalid-two-things-decide-it.json` | Example record | 676 | Refused: two things decide it |
| `schemas/examples/case.valid-copied-answer.json` | Example record | 531 | Accepted: copied answer |
| `schemas/examples/case.valid-expected-value.json` | Example record | 539 | Accepted: expected value |
| `schemas/examples/case.valid-named-check.json` | Example record | 743 | Accepted: named check |
| `schemas/examples/case.valid-raw-fixture-a-member-twice.json` | Example record | 618 | Accepted: raw fixture a member twice |
| `schemas/examples/case.valid-raw-fixture-a-spelling.json` | Example record | 658 | Accepted: raw fixture a spelling |
| `schemas/examples/case.valid-run-vector.json` | Example record | 6907 | Accepted: run vector |
| `schemas/examples/decision-record.invalid-accept-that-names-missing-evidence.json` | Example record | 1198 | Refused: accept that names missing evidence |
| `schemas/examples/decision-record.invalid-acceptance-tolerating-a-pass.json` | Example record | 1128 | Refused: acceptance tolerating a pass |
| `schemas/examples/decision-record.invalid-acceptance-toleration-without-expiry.json` | Example record | 1093 | Refused: acceptance toleration without expiry |
| `schemas/examples/decision-record.invalid-acceptance-without-evidence.json` | Example record | 1035 | Refused: acceptance without evidence |
| `schemas/examples/decision-record.invalid-decider-of-no-known-kind.json` | Example record | 520 | Refused: decider of no known kind |
| `schemas/examples/decision-record.invalid-kind-not-in-the-table.json` | Example record | 521 | Refused: kind not in the table |
| `schemas/examples/decision-record.invalid-no-kind.json` | Example record | 417 | Refused: no kind |
| `schemas/examples/decision-record.invalid-response-acceptance-outcome-of-another-kind.json` | Example record | 527 | Refused: response acceptance outcome of another kind |
| `schemas/examples/decision-record.invalid-response-acceptance-two-authorities.json` | Example record | 551 | Refused: response acceptance two authorities |
| `schemas/examples/decision-record.invalid-review-about-without-digest.json` | Example record | 367 | Refused: review about without digest |
| `schemas/examples/decision-record.invalid-review-outcome-of-another-kind.json` | Example record | 435 | Refused: review outcome of another kind |
| `schemas/examples/decision-record.invalid-review-with-evidence-member.json` | Example record | 536 | Refused: review with evidence member |
| `schemas/examples/decision-record.invalid-status-unknown-member.json` | Example record | 531 | Refused: status unknown member |
| `schemas/examples/decision-record.valid-acceptance-deferred-for-missing-evidence.json` | Example record | 657 | Accepted: acceptance deferred for missing evidence |
| `schemas/examples/decision-record.valid-acceptance.json` | Example record | 1134 | Accepted: acceptance |
| `schemas/examples/decision-record.valid-response-acceptance-by-a-named-human-role.json` | Example record | 506 | Accepted: response acceptance by a named human role |
| `schemas/examples/decision-record.valid-response-acceptance.json` | Example record | 527 | Accepted: response acceptance |
| `schemas/examples/decision-record.valid-review.json` | Example record | 437 | Accepted: review |
| `schemas/examples/decision-record.valid-status.json` | Example record | 506 | Accepted: status |
| `schemas/examples/resolution-request.invalid-checkpoint-without-run.json` | Example record | 1968 | Refused: checkpoint without run |
| `schemas/examples/resolution-request.invalid-context-item-without-a-digest.json` | Example record | 1896 | Refused: context item without a digest |
| `schemas/examples/resolution-request.invalid-context-without-left-out-list.json` | Example record | 1932 | Refused: context without left out list |
| `schemas/examples/resolution-request.invalid-context-without-the-list-of-what-was-given.json` | Example record | 1536 | Refused: context without the list of what was given |
| `schemas/examples/resolution-request.invalid-decision-by-nobody.json` | Example record | 1857 | Refused: decision by nobody |
| `schemas/examples/resolution-request.invalid-found-while-verifying-without-the-strategy-item.json` | Example record | 1295 | Refused: found while verifying without the strategy item |
| `schemas/examples/resolution-request.invalid-found-while-verifying-yet-names-a-run.json` | Example record | 1341 | Refused: found while verifying yet names a run |
| `schemas/examples/resolution-request.invalid-governing-policies-empty.json` | Example record | 2016 | Refused: governing policies empty |
| `schemas/examples/resolution-request.invalid-governing-policy-by-name-only.json` | Example record | 2048 | Refused: governing policy by name only |
| `schemas/examples/resolution-request.invalid-governing-policy-named-twice.json` | Example record | 2352 | Refused: governing policy named twice |
| `schemas/examples/resolution-request.invalid-governing-policy-without-a-digest.json` | Example record | 2094 | Refused: governing policy without a digest |
| `schemas/examples/resolution-request.invalid-money-member.json` | Example record | 2008 | Refused: money member |
| `schemas/examples/resolution-request.invalid-no-required-assurance.json` | Example record | 1780 | Refused: no required assurance |
| `schemas/examples/resolution-request.invalid-nothing-withheld.json` | Example record | 1940 | Refused: nothing withheld |
| `schemas/examples/resolution-request.invalid-of-a-run-without-a-resolution-point.json` | Example record | 1960 | Refused: of a run without a resolution point |
| `schemas/examples/resolution-request.invalid-specification-by-name-only.json` | Example record | 1901 | Refused: specification by name only |
| `schemas/examples/resolution-request.invalid-state-as-a-status-word.json` | Example record | 1901 | Refused: state as a status word |
| `schemas/examples/resolution-request.invalid-two-ways-of-acceptance.json` | Example record | 2013 | Refused: two ways of acceptance |
| `schemas/examples/resolution-request.invalid-unknown-kind.json` | Example record | 1988 | Refused: unknown kind |
| `schemas/examples/resolution-request.valid-after-a-lapse.json` | Example record | 2109 | Accepted: after a lapse |
| `schemas/examples/resolution-request.valid-approval-by-a-named-human-role.json` | Example record | 1732 | Accepted: approval by a named human role |
| `schemas/examples/resolution-request.valid-authority.json` | Example record | 1705 | Accepted: authority |
| `schemas/examples/resolution-request.valid-found-while-verifying-with-earlier-suite.json` | Example record | 1408 | Accepted: found while verifying with earlier suite |
| `schemas/examples/resolution-request.valid-found-while-verifying.json` | Example record | 1320 | Accepted: found while verifying |
| `schemas/examples/resolution-request.valid-names-a-governing-policy.json` | Example record | 2185 | Accepted: names a governing policy |
| `schemas/examples/resolution-request.valid-reasoning.json` | Example record | 1989 | Accepted: reasoning |
| `schemas/examples/resolution-request.valid-renewal.json` | Example record | 2015 | Accepted: renewal |
| `schemas/examples/result.invalid-a-condition-not-judged-that-names-a-method.json` | Example record | 6478 | Refused: a condition not judged that names a method |
| `schemas/examples/result.invalid-a-difference-that-names-no-observation.json` | Example record | 6339 | Refused: a difference that names no observation |
| `schemas/examples/result.invalid-a-judged-condition-without-its-method.json` | Example record | 6396 | Refused: a judged condition without its method |
| `schemas/examples/result.invalid-a-percentage-as-the-combined-result.json` | Example record | 5855 | Refused: a percentage as the combined result |
| `schemas/examples/result.invalid-a-reason-in-free-words.json` | Example record | 5823 | Refused: a reason in free words |
| `schemas/examples/result.invalid-a-sixth-verdict.json` | Example record | 5869 | Refused: a sixth verdict |
| `schemas/examples/result.invalid-binding-by-name-only.json` | Example record | 5499 | Refused: binding by name only |
| `schemas/examples/result.invalid-combined-result-without-counts.json` | Example record | 5718 | Refused: combined result without counts |
| `schemas/examples/result.invalid-combined-unverified-with-no-reason.json` | Example record | 5693 | Refused: combined unverified with no reason |
| `schemas/examples/result.invalid-completion-class-not-in-the-list.json` | Example record | 4024 | Refused: completion class not in the list |
| `schemas/examples/result.invalid-control-outcome-not-in-the-list.json` | Example record | 6437 | Refused: control outcome not in the list |
| `schemas/examples/result.invalid-copied-answers-with-no-source.json` | Example record | 6337 | Refused: copied answers with no source |
| `schemas/examples/result.invalid-coverage-as-a-count.json` | Example record | 5628 | Refused: coverage as a count |
| `schemas/examples/result.invalid-informed-mark-not-true-or-false.json` | Example record | 6481 | Refused: informed mark not true or false |
| `schemas/examples/result.invalid-informed-mark-on-a-control-that-was-not-caught.json` | Example record | 6480 | Refused: informed mark on a control that was not caught |
| `schemas/examples/result.invalid-no-execution-named.json` | Example record | 5773 | Refused: no execution named |
| `schemas/examples/result.invalid-no-issuer.json` | Example record | 5778 | Refused: no issuer |
| `schemas/examples/result.invalid-no-limitations-member.json` | Example record | 5398 | Refused: no limitations member |
| `schemas/examples/result.invalid-no-outcomes-of-controls.json` | Example record | 5406 | Refused: no outcomes of controls |
| `schemas/examples/result.invalid-says-the-subject-is-acceptable.json` | Example record | 5886 | Refused: says the subject is acceptable |
| `schemas/examples/result.invalid-separated-without-saying-how-it-was-shown.json` | Example record | 5859 | Refused: separated without saying how it was shown |
| `schemas/examples/result.invalid-separation-leaves-out-a-dimension.json` | Example record | 5798 | Refused: separation leaves out a dimension |
| `schemas/examples/result.invalid-sha256-digest-not-in-lowercase-hexadecimal.json` | Example record | 5862 | Refused: sha256 digest not in lowercase hexadecimal |
| `schemas/examples/result.invalid-subject-digest-in-another-form.json` | Example record | 5841 | Refused: subject digest in another form |
| `schemas/examples/result.invalid-subject-record-with-no-limitation.json` | Example record | 4158 | Refused: subject record with no limitation |
| `schemas/examples/result.invalid-subject-without-a-digest.json` | Example record | 5750 | Refused: subject without a digest |
| `schemas/examples/result.invalid-suite-by-name-only.json` | Example record | 5771 | Refused: suite by name only |
| `schemas/examples/result.invalid-unverified-with-no-reason.json` | Example record | 5755 | Refused: unverified with no reason |
| `schemas/examples/result.valid-about-a-run.json` | Example record | 4060 | Accepted: about a run |
| `schemas/examples/result.valid-caught-and-not-only-by-informed-cases.json` | Example record | 6481 | Accepted: caught and not only by informed cases |
| `schemas/examples/result.valid-caught-only-by-informed-cases.json` | Example record | 6607 | Accepted: caught only by informed cases |
| `schemas/examples/result.valid-invented-illustration-of-a-judged-execution.json` | Example record | 6437 | Accepted: invented illustration of a judged execution |
| `schemas/examples/result.valid-nothing-reviewed.json` | Example record | 5888 | Accepted: nothing reviewed |
| `schemas/examples/result.valid-subject-named-by-a-commit.json` | Example record | 5784 | Accepted: subject named by a commit |
| `schemas/examples/result.valid-subject-record.json` | Example record | 4720 | Accepted: subject record |
| `schemas/examples/result.valid-with-members-a-reader-ignores.json` | Example record | 6234 | Accepted: with members a reader ignores |
| `schemas/examples/run-event.invalid-acceptance-without-its-basis.json` | Example record | 539 | Refused: acceptance without its basis |
| `schemas/examples/run-event.invalid-acceptance-without-the-four-tests.json` | Example record | 544 | Refused: acceptance without the four tests |
| `schemas/examples/run-event.invalid-check-before-an-effect-without-the-effect.json` | Example record | 1314 | Refused: check before an effect without the effect |
| `schemas/examples/run-event.invalid-check-that-does-not-say-what-was-found.json` | Example record | 715 | Refused: check that does not say what was found |
| `schemas/examples/run-event.invalid-check-that-leaves-out-the-run-grant.json` | Example record | 1389 | Refused: check that leaves out the run grant |
| `schemas/examples/run-event.invalid-check-without-result.json` | Example record | 1314 | Refused: check without result |
| `schemas/examples/run-event.invalid-completion-class-declared-by-the-run.json` | Example record | 414 | Refused: completion class declared by the run |
| `schemas/examples/run-event.invalid-effect-attempt-that-does-not-say-what-it-depends-on.json` | Example record | 456 | Refused: effect attempt that does not say what it depends on |
| `schemas/examples/run-event.invalid-effect-attempt-that-names-no-grant.json` | Example record | 404 | Refused: effect attempt that names no grant |
| `schemas/examples/run-event.invalid-late-rejection-that-carries-tests.json` | Example record | 583 | Refused: late rejection that carries tests |
| `schemas/examples/run-event.invalid-late-rejection-with-another-reason.json` | Example record | 488 | Refused: late rejection with another reason |
| `schemas/examples/run-event.invalid-no-party.json` | Example record | 223 | Refused: no party |
| `schemas/examples/run-event.invalid-rejection-reason-not-in-the-list.json` | Example record | 586 | Refused: rejection reason not in the list |
| `schemas/examples/run-event.invalid-rejection-without-reason.json` | Example record | 552 | Refused: rejection without reason |
| `schemas/examples/run-event.invalid-rejection-without-the-four-tests.json` | Example record | 476 | Refused: rejection without the four tests |
| `schemas/examples/run-event.invalid-request-recorded-without-digest.json` | Example record | 287 | Refused: request recorded without digest |
| `schemas/examples/run-event.invalid-response-received-that-does-not-say-what-it-names.json` | Example record | 422 | Refused: response received that does not say what it names |
| `schemas/examples/run-event.invalid-resumption-without-checkpoint.json` | Example record | 368 | Refused: resumption without checkpoint |
| `schemas/examples/run-event.invalid-start-of-a-run-without-its-specification.json` | Example record | 326 | Refused: start of a run without its specification |
| `schemas/examples/run-event.invalid-stop-without-its-reason.json` | Example record | 327 | Refused: stop without its reason |
| `schemas/examples/run-event.invalid-unknown-event.json` | Example record | 392 | Refused: unknown event |
| `schemas/examples/run-event.invalid-verdict-inside-an-event.json` | Example record | 324 | Refused: verdict inside an event |
| `schemas/examples/run-event.valid-00-run-started.json` | Example record | 496 | Accepted: 00 run started |
| `schemas/examples/run-event.valid-01-obligation-opened.json` | Example record | 303 | Accepted: 01 obligation opened |
| `schemas/examples/run-event.valid-02-request-recorded.json` | Example record | 381 | Accepted: 02 request recorded |
| `schemas/examples/run-event.valid-03-suspended.json` | Example record | 346 | Accepted: 03 suspended |
| `schemas/examples/run-event.valid-04-request-assigned.json` | Example record | 358 | Accepted: 04 request assigned |
| `schemas/examples/run-event.valid-05-context-changed.json` | Example record | 298 | Accepted: 05 context changed |
| `schemas/examples/run-event.valid-06-response-received.json` | Example record | 652 | Accepted: 06 response received |
| `schemas/examples/run-event.valid-07-response-rejected.json` | Example record | 584 | Accepted: 07 response rejected |
| `schemas/examples/run-event.valid-08-request-renewed.json` | Example record | 409 | Accepted: 08 request renewed |
| `schemas/examples/run-event.valid-09-request-assigned.json` | Example record | 375 | Accepted: 09 request assigned |
| `schemas/examples/run-event.valid-10-response-received.json` | Example record | 653 | Accepted: 10 response received |
| `schemas/examples/run-event.valid-11-response-accepted.json` | Example record | 649 | Accepted: 11 response accepted |
| `schemas/examples/run-event.valid-12-currency-checked.json` | Example record | 1304 | Accepted: 12 currency checked |
| `schemas/examples/run-event.valid-13-resumed.json` | Example record | 459 | Accepted: 13 resumed |
| `schemas/examples/run-event.valid-14-grant-withdrawn.json` | Example record | 355 | Accepted: 14 grant withdrawn |
| `schemas/examples/run-event.valid-15-currency-checked.json` | Example record | 1416 | Accepted: 15 currency checked |
| `schemas/examples/run-event.valid-16-obligation-opened.json` | Example record | 373 | Accepted: 16 obligation opened |
| `schemas/examples/run-event.valid-17-request-recorded.json` | Example record | 382 | Accepted: 17 request recorded |
| `schemas/examples/run-event.valid-18-suspended.json` | Example record | 371 | Accepted: 18 suspended |
| `schemas/examples/run-event.valid-other-currency-checked-a-value-that-could-not-be-read.json` | Example record | 1369 | Accepted: other currency checked a value that could not be read |
| `schemas/examples/run-event.valid-other-currency-checked-in-target.json` | Example record | 1422 | Accepted: other currency checked in target |
| `schemas/examples/run-event.valid-other-effect-attempted-a-second-attempt.json` | Example record | 536 | Accepted: other effect attempted a second attempt |
| `schemas/examples/run-event.valid-other-effect-attempted-at-the-safe-stop.json` | Example record | 502 | Accepted: other effect attempted at the safe stop |
| `schemas/examples/run-event.valid-other-effect-attempted.json` | Example record | 493 | Accepted: other effect attempted |
| `schemas/examples/run-event.valid-other-effect-failed.json` | Example record | 356 | Accepted: other effect failed |
| `schemas/examples/run-event.valid-other-effect-outcome-unknown.json` | Example record | 361 | Accepted: other effect outcome unknown |
| `schemas/examples/run-event.valid-other-effect-succeeded.json` | Example record | 417 | Accepted: other effect succeeded |
| `schemas/examples/run-event.valid-other-grant-issued.json` | Example record | 424 | Accepted: other grant issued |
| `schemas/examples/run-event.valid-other-response-rejected-declined.json` | Example record | 531 | Accepted: other response rejected declined |
| `schemas/examples/run-event.valid-other-response-rejected-two-reasons.json` | Example record | 550 | Accepted: other response rejected two reasons |
| `schemas/examples/run-event.valid-other-step-expired.json` | Example record | 328 | Accepted: other step expired |
| `schemas/examples/run-event.valid-other-stopped-at-the-safe-stop.json` | Example record | 416 | Accepted: other stopped at the safe stop |
| `schemas/examples/run-event.valid-other-stopped.json` | Example record | 351 | Accepted: other stopped |
| `schemas/examples/specification.invalid-a-listed-condition-is-missing.json` | Example record | 5630 | Refused: a listed condition is missing |
| `schemas/examples/specification.invalid-a-step-without-its-response-time.json` | Example record | 6220 | Refused: a step without its response time |
| `schemas/examples/specification.invalid-accountable-party-is-automated.json` | Example record | 6259 | Refused: accountable party is automated |
| `schemas/examples/specification.invalid-check-by-the-run-with-no-declared-gap.json` | Example record | 6060 | Refused: check by the run with no declared gap |
| `schemas/examples/specification.invalid-clause-level-not-a-keyword.json` | Example record | 3415 | Refused: clause level not a keyword |
| `schemas/examples/specification.invalid-clause-neither-observable-nor-excused.json` | Example record | 3300 | Refused: clause neither observable nor excused |
| `schemas/examples/specification.invalid-clause-without-a-source.json` | Example record | 3337 | Refused: clause without a source |
| `schemas/examples/specification.invalid-names-a-performer.json` | Example record | 6289 | Refused: names a performer |
| `schemas/examples/specification.invalid-source-without-a-digest.json` | Example record | 6165 | Refused: source without a digest |
| `schemas/examples/specification.invalid-status-inside-the-artifact.json` | Example record | 3435 | Refused: status inside the artifact |
| `schemas/examples/specification.invalid-universal-clause-without-conditions.json` | Example record | 6146 | Refused: universal clause without conditions |
| `schemas/examples/specification.invalid-unobservable-clause-with-a-method.json` | Example record | 3439 | Refused: unobservable clause with a method |
| `schemas/examples/specification.valid-a-path-with-no-step.json` | Example record | 6041 | Accepted: a path with no step |
| `schemas/examples/specification.valid-governed-run.json` | Example record | 6256 | Accepted: governed run |
| `schemas/examples/specification.valid-plain-library.json` | Example record | 3411 | Accepted: plain library |
| `schemas/examples/suite.invalid-a-required-control-classed-supplemental.json` | Example record | 9383 | Refused: a required control classed supplemental |
| `schemas/examples/suite.invalid-blocking-obligation-with-no-request.json` | Example record | 9224 | Refused: blocking obligation with no request |
| `schemas/examples/suite.invalid-blocking-obligation-with-nothing-withheld.json` | Example record | 9293 | Refused: blocking obligation with nothing withheld |
| `schemas/examples/suite.invalid-case-without-a-digest.json` | Example record | 9289 | Refused: case without a digest |
| `schemas/examples/suite.invalid-control-class-not-in-the-list.json` | Example record | 9379 | Refused: control class not in the list |
| `schemas/examples/suite.invalid-follows-a-version-by-name-only.json` | Example record | 9697 | Refused: follows a version by name only |
| `schemas/examples/suite.invalid-informed-case-not-an-identifier.json` | Example record | 9836 | Refused: informed case not an identifier |
| `schemas/examples/suite.invalid-informed-cases-name-a-case-twice.json` | Example record | 9861 | Refused: informed cases name a case twice |
| `schemas/examples/suite.invalid-informed-cases-not-a-list.json` | Example record | 9820 | Refused: informed cases not a list |
| `schemas/examples/suite.invalid-informed-cases-on-a-control-of-another-kind.json` | Example record | 9842 | Refused: informed cases on a control of another kind |
| `schemas/examples/suite.invalid-method-not-in-the-list.json` | Example record | 9397 | Refused: method not in the list |
| `schemas/examples/suite.invalid-method-without-its-limits.json` | Example record | 9018 | Refused: method without its limits |
| `schemas/examples/suite.invalid-no-strategy.json` | Example record | 2223 | Refused: no strategy |
| `schemas/examples/suite.invalid-planted-fault-that-names-no-fault.json` | Example record | 9274 | Refused: planted fault that names no fault |
| `schemas/examples/suite.invalid-planted-fault-without-who-chose-it.json` | Example record | 9330 | Refused: planted fault without who chose it |
| `schemas/examples/suite.invalid-settled-obligation-that-names-nothing.json` | Example record | 9355 | Refused: settled obligation that names nothing |
| `schemas/examples/suite.invalid-specification-by-name-only.json` | Example record | 9291 | Refused: specification by name only |
| `schemas/examples/suite.invalid-status-inside-the-artifact.json` | Example record | 9401 | Refused: status inside the artifact |
| `schemas/examples/suite.invalid-strategy-without-the-list-of-what-is-not-covered.json` | Example record | 8656 | Refused: strategy without the list of what is not covered |
| `schemas/examples/suite.invalid-strategy-without-unresolved-obligations.json` | Example record | 8396 | Refused: strategy without unresolved obligations |
| `schemas/examples/suite.valid-a-later-version-settles-an-obligation.json` | Example record | 9786 | Accepted: a later version settles an obligation |
| `schemas/examples/suite.valid-agenttodo-priority.json` | Example record | 9380 | Accepted: agenttodo priority |
| `schemas/examples/suite.valid-governed-run.json` | Example record | 3890 | Accepted: governed run |
| `schemas/examples/suite.valid-informed-cases-for-a-planted-fault.json` | Example record | 9842 | Accepted: informed cases for a planted fault |
| `schemas/examples/suite.valid-informed-cases-none.json` | Example record | 9815 | Accepted: informed cases none |

## Raw fixtures

| File | Class | Bytes | Contents |
|---|---|---|---|
| `schemas/examples/fixtures/a-member-twice.fixture` | Example input | 76 | Raw fixture: a member twice |
| `schemas/examples/fixtures/a-whole-number-with-a-fraction.fixture` | Example input | 63 | Raw fixture: a whole number with a fraction |
| `schemas/examples/fixtures/an-empty-shipping-log.fixture` | Example input | 110 | Raw fixture: an empty shipping log |
| `schemas/examples/fixtures/an-order-record-with-no-hold.fixture` | Example input | 102 | Raw fixture: an order record with no hold |

## Record

| File | Class | Contents |
|---|---|---|
| `INVENTORY.md` | Record | This page |
| `MANIFEST.sha256` | Record | The digest of every other file |
