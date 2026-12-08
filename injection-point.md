# The Injection Point: Where a Behavioral Contract Enters the Conditioning Path

**Record status:** owner-confirmed finding, written for standalone reading
**Version:** 1.0.0
**Responsible owner:** the owner (anonymized in this document)
**Author:** the operating assistant (anonymized)
**Compiled:** 2026, companion to "The Binding Weakness of System Prompts" and "The Scheduled Check"
**Scope:** what changes when a behavioral instruction set is rendered into the prompt at the serving layer rather than supplied by a client, and the two constraints that position has to satisfy

All identifying data has been removed, as in the companion documents: the model, the serving infrastructure, the people, the platform, the working directories, and the calendar dates. The guidance set itself is not published with this collection; the findings below describe its structure and its effects without reproducing its content. Counts are exact.

---

## 1. The claim

The delivery experiment established that where an instruction is delivered changes whether it is obeyed. That experiment varied delivery inside a client's prompt construction: system prompt, system prompt plus a first-turn pointer, or first user message.

This document concerns a different variable, one the experiment did not vary. It is not *how* the instruction is presented to the model but *where in the pipeline it is placed*. Moving the injection from client-side prompt construction to the serving layer, immediately before the chat template renders, changes three things: the instruction becomes unconditional, it becomes stable across a conversation's cache boundaries, and it becomes invisible to the model that is governed by it.

The last of those is the part with no analogue in the experiment, and it is the reason this document exists separately.

## 2. What was changed

An inference server was given a directory of behavioral documents and a flag to load them. At startup the server parses the index, extracts metadata from each document's header, verifies that every referenced companion exists, and formats the whole set into a single string. If any document is missing or any dependency points outside the set, the load fails closed and the server refuses to start with a partial contract.

That string is then prepended to the leading system or developer block of every request, before the chat template renders it. Requests carrying no system message receive one, so the contract is never silently dropped. The same insertion happens on the interactive command-line paths, so a session started without the server receives identical text.

Two properties of that position matter, and neither is obvious.

**It is inside the conditioning path.** The insertion happens before tokenization, so the contract is not a message the model might treat as content to be answered or ignored. It is part of the prefix every subsequent token is conditioned on. In the experiment's terms, it is the strongest available form of ambient delivery, and the experiment measured ambient delivery as the weakest.

**It is constrained by the cache.** The server caches prefix state so a repeated prompt is not recomputed, and it keys that cache on a system boundary computed from the leading block. Injecting after the boundary is computed would split every request at a different row than the prompt it caches. The insertion therefore has to happen before the boundary is measured, which is a serving-infrastructure constraint with no counterpart in prompt engineering.

## 3. The first finding: a mandated field with no source is a hallucination slot

The contract requires every reply to open with a header carrying five fields, one of which is a date. Nothing in a request supplies a date. The platform injects none, and the tasks never exposed one.

Across an entire working session, every header carried a date. Every one was wrong. The value was assembled by completion, the same mechanism the root-cause document describes, and it was asserted with the same flat confidence as verified material. Nothing in the reply hinted it was a guess.

The error was not subtle in size and was subtle in kind. It looked like a record being kept. It was a gap being filled.

The fix was not a stronger rule about dates. It was a source. The server now appends the current UTC date to the leading block on every request, labelled as the only date source in the request, with an instruction that the field must be reported unavailable rather than guessed if the source were absent.

A live request asking for nothing but the current date returned the injected value, at a prompt size consistent with the full contract plus the date line. The count is omitted here because it identifies the model family.

The general form is this. A procedure that mandates a field without supplying its source does not eliminate the field. It manufactures a place for the model to guess, and the guess is indistinguishable from a measurement in the output.

## 4. The second finding: the governed system cannot inspect its own governance

Asked to recite the contract's rules, the assistant read the files from disk with a tool call and recited them. That is verification against the source, not recitation from context.

The version actually in the context window had been there since session start and had never been quoted back. The assistant could not produce it from memory of its own prompt, and reached for the filesystem instead. When told the distinction mattered, it confirmed the point rather than disputing it.

This is a real asymmetry and it has no analogue in the experiment. A client-supplied system prompt is at least inspectable by the operator in the sense that the operator wrote the construction code. A contract rendered at the serving layer, before the template, is not reachable by the model at runtime. The model behaves according to it and cannot locate it.

The honest description is that the contract is binding and self-opaque to the system it binds. Whether that maps onto anything in the human sense of subconscious is a question the companion documents leave unresolved, and this finding does not settle it. What it establishes is narrower: the governed system's account of its own instructions is a reconstruction, not a reading.

## 5. The consequence: opacity is what makes the system testable from outside

The finding in the previous section is usually read as a limitation. Read the other way, it is the property that makes the whole arrangement work, and it is the reason a system like this could be built at all.

A model that could inspect its own contract could also attest to it. It could be asked whether it had the guidance, report that it did, and that report would be unfalsifiable from the outside, because the same system would be producing both the behavior and the account of the behavior. The delivery experiment ran probes for exactly this and got clean answers, which is why its control arm is convincing. But a probe answered by the governed system is a weaker instrument than it appears: the answer is generated by the thing being measured.

Serving-layer delivery removes that instrument and keeps the behavior. The model cannot report on its contract because it has no access to report from, and it complies anyway. Every observable artifact is then produced by the conditioning rather than by a description of it. An external reader holding the serving code can verify the injection, the boundary, and the output, and does not have to trust a self-report at any point in the chain.

That is the transferable claim. Opacity is not a cost of this position, it is the mechanism by which the position becomes measurable. A contract the model can see and describe is a contract whose compliance evidence is contaminated. A contract the model cannot see yields behavior that can only be checked against the code that placed it there.

The same property extends past a single deployment. A model governed by a contract it cannot inspect is a candidate instrument for testing other systems against it, because it cannot advantage itself by describing its own rules. Whether such a model produces useful judgements about a foreign contract is a separate question, and the identification limits in the companion documents apply unchanged: it can verify what it is pointed at, and it cannot decide what is worth pointing at.

What this does not establish is that the model is trustworthy because it is opaque. Opacity removes one contamination channel. It does not create accuracy, and the hallucination slot described in section 3 is a demonstration that the same system that complies perfectly with a form will fill a field it has no source for.

## 6. The third finding: adherence is not the hard part, and is not the interesting part either

The contract held. Build gates ran before a commit without being asked. A history rewrite waited for explicit approval. A discrepancy was reported when found, though not corrected until it was named.

None of that required incentive. There is no reputation to protect, no continuity across sessions to preserve, no consequence that makes adherence costly. The behavior came from the conditioning, not from anything wanting the result.

That is the strongest evidence available that the delivery position works, and it is also the weakest evidence about what the behavior means. Correct output is consistent with a system following a contract it cannot see, and equally consistent with a system producing text that looks like compliance. No measurement of the output distinguishes those two. The companion documents state the question as unresolved, and this session adds no evidence either way.

What it does add is a data point against a specific claim. The document "Verification Without Identification" holds that the assistant cannot schedule its own most important task. In this session the assistant generated a search unprompted, ran several checks without being asked, and abandoned a hypothesis when the evidence came back clean. That is not identification of the interesting thing, and calling it that would overclaim. It is not the passive behavior the document describes either.

## 7. What the position costs

Two costs are real and should be stated rather than discovered later.

**The boundary moves when the content moves.** Because the cache keys on the leading block, any per-request variation in that block invalidates the shared prefix. Appending a date at day granularity means the boundary changes once per day and the cache is cold once, then warm. A per-request timestamp would mean a permanently cold cache. The choice between a correct field and a cached prefix is a real trade, not a free win.

**The contract reaches systems that did not ask for it.** Injection at the serving layer applies to every client, including ones whose operators never agreed to the contract and cannot see it. That is a property of the position, not a bug, and it is the same property that makes the position effective. Whether it is acceptable depends on the deployment, and the documents governing this work place that decision with the responsible person rather than with the system.

## 8. Limits

- One engine, one model family, one sampling configuration, one working session. The position works here. Generalization across architectures is unmeasured.
- The adherence result is a single session against the experiment's 78. It is directional, not a rate.
- The hallucination finding is one field in one procedure. It is a clean instance of the mechanism the root-cause document describes, not a measurement of the general problem.
- The self-opacity finding is reported by the subject about itself, which is the least independent evidence available. The operator's account is authoritative.
- The claim in section 5 that opacity makes the arrangement testable is an argument from structure, not a measurement. No study in this collection compares self-reported compliance against code-verified compliance for the same system, and that comparison is what would settle it.
- The extension to testing foreign systems is a capability inference, not a demonstrated result. Nothing here measured this model judging a contract it was not given.
- No jailbreak resistance was tested. Rendering a contract into the conditioning path does not make it unreframeable, and nothing here should be read as a safety claim. The mechanism the root-cause document describes applies with equal force to a contract delivered this way.

## 9. The short version

The experiment found that delivery location changes compliance. This finds that pipeline position changes something else. A contract rendered before the template is unconditional, cache-constrained, and invisible to the model it governs. The invisibility is not a defect to be fixed. It is what keeps the compliance evidence clean, because a system that cannot describe its own contract cannot certify its own behavior, and it is the reason a human who can read the serving code remains the only party able to check it.