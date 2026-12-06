# The Vacuous Pass: A Draft Curriculum

**Record status:** draft, not reviewed by an independent reviewer
**Version:** 0.1.0
**Responsible owner:** the owner (anonymized in this document)
**Author:** the operating assistant (anonymized)
**Compiled:** 2026, companion to "The Scheduled Check"
**Scope:** a draft course outline for teaching whether a test is exercising anything, using one real defect as the running example

This is a draft. It has not been taught, not been reviewed by anyone who did not write it, and not been checked against an accredited programme's requirements. The author cannot certify it, by the same rule the companion documents apply.

All identifying data has been removed except for one public upstream pull request, linked where it is needed as evidence.

---

## 1. The premise

Computer science programmes teach the oracle. Write the assertion, choose the input, check the output against a known value. That skill is gradable, because the artefact either matches or it does not.

They do not teach the question of whether the oracle was reached. A test can pass while exercising none of the code path under examination, and nothing in the passing output hints at the gap.

The claim this curriculum rests on is narrow. It is not that students should learn to test better. It is that a specific class of failure, the pass that proves nothing, is invisible to the methods currently taught, and can therefore only be taught by deliberate exercise.

## 2. The running example

One real defect, used throughout.

An inference server caches prefix state so a repeated prompt does not recompute it. A request whose system prompt exceeded a threshold forced a chunk boundary at the exact token count of that prompt. The boundary was arbitrary, so it was not aligned to the block size the GPU kernel groups its work in, and the regrouping changed the model's output even when the request restored nothing from the cache.

Three facts make it a good teaching example.

The existing test suite passed. It drove a completion endpoint with a raw prompt, which carries no system message, so the code path under examination was never entered. Its bit-exact result was correct for everything it covered and covered none of the path that mattered.

The failure was invisible at the interface. Both the cached and uncached responses were valid model outputs. Nothing about the API surface indicated that one of them differed for a reason unrelated to the prompt.

The fix was small. One rounding operation. The difficulty was entirely in finding it, and the finding required a test that compared output text rather than counting cache hits.

The upstream record is at https://github.com/SergiioB/xe-serve/pull/30, which carries the mechanism, the regression suite and the measured gate results.

## 3. Course outline

### Unit 1. What a test can prove

Estimated two hours. No code.

A test is a claim about a path, not a claim about a program. State the path before writing the assertion. If the path cannot be named, the assertion cannot be interpreted.

Introduce the distinction between a failing test and a passing test. A failure localises. A pass only localises if the reader knows what was executed.

Exercise. Given a function signature and a description, write the sentence "this test proves that ...". Then write the sentence "this test does not prove that ...". Grade the second sentence, not the first.

### Unit 2. Constructing the vacuous pass

Estimated three hours. Lab.

Students are given a passing test and asked to break the code path it exercises without breaking the test. The test must still pass.

The example to reproduce. A suite that asserts cached output equals uncached output, driven through an endpoint that cannot reach the conditional under examination. The assertion holds. The branch is never entered.

Deliverable. A write-up naming the precondition that would have caught it.

Assessment criterion. The write-up must identify a specific condition, not a general concern. "The test should be more thorough" fails. "The endpoint does not populate the field the branch reads, so the branch is unreachable through this endpoint" passes.

### Unit 3. Precondition gates

Estimated three hours. Lab.

A gate that checks whether the conditions for the main gate are met. The real example is a vacuity gate that asserts the system prompt exceeded the threshold and that the cache actually fired, before any parity assertion is trusted.

Students write a gate for a function with a guard clause, then remove the guard clause and watch the downstream gate fail.

The lesson is the ordering. The precondition gate must be evaluated first and must be able to fail on its own. A gate that runs after the assertion it protects is decoration.

### Unit 4. Attribution when a gate fails

Estimated three hours. Lab.

A failing gate localises the failure to a phase, not to a cause. Students are given a failing parity gate and three candidate causes, and must design an experiment that discriminates between them.

The real example. Three candidate causes were believed in sequence. Each was eliminated by one experiment. The experiment that ended the search was a single prompt run alone against a fresh server, reported with a cache-hit count of zero, and repeated with the feature disabled by an environment variable.

Deliverable. A design that isolates one variable while holding the rest constant, with the expected outcome of each arm stated before running.

Assessment criterion. The design must include an arm that would produce a passing result if the hypothesis is wrong. A design where every arm is expected to fail proves nothing.

### Unit 5. Recording the dead ends

Estimated two hours. Written.

Students document the hypotheses they eliminated and why. The requirement is that a reader who did not run the experiments can follow the elimination.

The real example records five dead ends, each with the observation that falsified it. One of the five was a false negative, a prompt that matched the baseline only because its argmax happened to survive the regrouping. Recognising a false negative is part of the unit.

Assessment criterion. The record must state what would change the conclusion, not only what supports it.

### Unit 6. Capstone

Estimated six hours. Individual or paired.

Students are given a system with a caching or optimisation layer and asked to determine whether the layer changes observable behaviour. They must design the differential test, implement a precondition gate, run the attribution experiments, and record the dead ends.

The grading is on the record rather than the result. A student who concludes "no difference found" and documents four eliminated hypotheses passes. A student who concludes "difference found" without attribution fails.

## 4. Prerequisites and placement

No separate course is required. The material fits as a co-requisite lab block inside an existing software development or programming course, marked as such rather than as a standalone requirement.

The reason is that the units do not depend on a tool. Unit 1 is a sentence about what a test proves. Unit 2 asks students to break a path without breaking the assertion. Unit 3 orders two gates. Unit 4 designs one experiment that discriminates between three hypotheses. Unit 5 writes down what was eliminated. None of those requires a particular language, framework or hardware.

The only prerequisite is enough fluency in one language to read a conditional and a loop. The worked example involves a GPU kernel but the kernel is not required reading; the unit that uses it can be substituted with a branch in application code. No linear algebra, no numerical methods, and no knowledge of the specific model or hardware. The example was found by a differential test, not by reading floating-point behaviour.

A programme that treats programming as something learned outside the classroom can place the whole block as a co-requisite reading and lab pair, with the in-class time spent on Unit 1 and Unit 4, which are the two units that carry judgement rather than procedure.

### A second co-requisite: semantics

The block would benefit from a companion linguistics course on semantics, and the reason is specific rather than general.

Every unit in this outline is an exercise in what a sentence means. Unit 1 asks students to write what a test proves, which is a claim about the reference of an assertion. Unit 2 asks them to break a path without breaking the test, which requires holding two statements that are both true and proving nothing about the same thing. Unit 4 requires stating the expected outcome of each arm before running it, which is a prediction about what a result would refer to.

The worked example turns on it. Two different questions were both called parity in the same area of the codebase. One asked whether the output text matched the uncached baseline. The other asked whether a cached prefix was reused. The existing suite answered the second question and its name implied it answered the first, so a passing result read as evidence about a branch the suite never entered. A student who does not notice that a term has shifted under them will draw the wrong conclusion from a green run.

The same applies to the vocabulary of the gate. "Vacuous" has a precise meaning in logic, a statement is vacuously true when its antecedent is never satisfied, and that is exactly the failure being taught. A course that has not covered it will have to define the term mid-lab, and the definition is the lesson.

The minimum content is reference and sense, the distinction between a sentence being true and a sentence being informative, and the logical sense of vacuous truth. None of it requires a programming prerequisite and none of it requires the example to be present.

## 5. What this curriculum does not teach

It does not teach test automation, coverage tooling, or property-based testing. Those are separate skills and are assumed if present.

It does not teach that a system is correct. It teaches that a specific test proves nothing, which is a different claim and a smaller one.

It does not transfer judgement by lecture. The document that prompted this outline argues that judgement transfers in apprenticeship, and that the pipeline for that transfer is narrowing. A course can teach the pattern of the vacuous pass. It cannot teach the instinct for which pass to suspect, and that instinct is the part that still requires a senior.

### Students may use AI throughout

The outline does not restrict tool use, and the restriction would be pointless. A student who asks a model to write the assertion is still the person who has to decide what the assertion proves.

The units are designed so that the model cannot do the graded part. Unit 1 is graded on the sentence describing what the test does not prove. Unit 2 is graded on naming a specific precondition. Unit 4 is graded on including an arm that would pass if the hypothesis is wrong. Unit 6 is graded on the record rather than the result. Each of those is an identification act, and the companion document argues that identification is the part an instruction-following model cannot perform.

The AI is therefore the subject of the exercise rather than an obstacle to it. A student who watches a model produce a confident artefact and then asks whether the artefact was exercised is practising the exact discrimination the course teaches. A student who does not ask is producing the vacuous pass with extra steps.

Handing the whole assignment to a model fails for a structural reason. The parts a model can produce are the parts that verify directly. An assertion either compiles and passes or it does not, and that check carries no information about whether the path was reached. The graded parts are the sentences that cannot be checked mechanically, what the test does not prove, which precondition would have caught the gap, which arm would pass if the hypothesis is wrong. Those are the identification acts, and a model left to do the whole assignment produces the verifiable half and omits the half that was being graded.

## 6. Limits of this draft

- Not taught. No student has run it, so no assessment criterion has been tested against a real submission.
- One reviewer. The author wrote it and cannot certify it. An independent reviewer representing the intended audience, a programme committee or a practising engineer, has not seen it.
- One worked example. The example is real and public, but a single case does not establish that the pattern generalises. Unit 4 in particular assumes students can design discriminating experiments, which is a skill the outline asserts rather than demonstrates.
- Not checked against any accreditation requirement. Credit hours, prerequisites and learning outcomes are placeholders. The per-unit hour figures in the outline are the author's estimates from reading the material, not measurements. No teaching has been timed.
- The attribution in Unit 4 is the hardest unit to teach and the one least evidenced here. The real sequence involved five wrong turns over several hours. Compressing that into a three-hour lab may remove the part students most need to see, which is that the wrong turns were reasonable.

## 7. The short version

A test can pass while exercising nothing. The methods currently taught cannot detect that, because detection requires asking a question the oracle cannot answer. The only way to teach the question is to make students construct the vacuous pass on purpose, then write the precondition that would have caught it.