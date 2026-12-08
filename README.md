# Ramblings about AI

An ongoing collection of written findings about how large language models actually behave. Each document is self-contained: it states its claim, its evidence, its limits, and can be read on its own. Identifying details are removed from everything here, and counts are exact.

New findings get added as they happen, one document each, indexed below.

## Index

### The delivery experiment (first series, 2026)

A single controlled experiment on how the delivery of instructions affects model compliance, and what chasing one missing reply header revealed about how these models are built. The three documents form a set and read best in order.

1. [The Binding Weakness of System Prompts](system-prompt-weakness.md) — the experiment itself: a behavioral instruction set delivered four ways, adherence running 18/21, 14/21, 15/18, and 18/18. A system prompt can make information available but cannot make behavior binding.
2. [One Dynamic, Three Failures](root-dynamic-three-failures.md) — the root cause: the learned objective creates the gap, the architecture makes it stick, stochasticity makes it a lottery, and compliance failures, hallucination, and jailbreak susceptibility are one dynamic wearing three hats.
3. [Verification Without Identification](verification-without-identification.md) — the division of labor: the assistant verifies what it is pointed at; the identification act belongs to the human, and the operational rules that implies.

*Short version of the series:* the tokens were in the same context window in every arm. The only difference was whether they ever became the object of the model's own generation. Text that is never answered is text that is never weighted.

### The operating-document series (second series, 2026)

What a written operating set changes about who does which work, written from a long working session in which an assistant bound to such a set found and fixed a numerical divergence in an inference server.

1. [The Scheduled Check](scheduled-check-mentorship.md) — what scheduling the verification task buys a senior engineer, and why the part that cannot be scheduled is the part that transfers only in conversation. Written from the session behind [SergiioB/xe-serve#30](https://github.com/SergiioB/xe-serve/pull/30), where a parity test that should have passed turned out to be a numerical divergence in a cached inference path.
2. [The Vacuous Pass](vacuous-pass-curriculum.md) — a draft curriculum for teaching whether a test is exercising anything. Six units built around one real defect, graded on the record rather than the result. Draft, untaught, and not certified by its author.
3. [The Injection Point](injection-point.md) — what changes when the operating set is rendered into the prompt at the serving layer instead of by the client: unconditional delivery, a cache-boundary constraint with no prompt-engineering analogue, a mandated field that became a hallucination slot until it was given a source, and a contract the governed model cannot inspect. The opacity turns out to be the point rather than the cost, because a system that cannot describe its own contract cannot certify its own compliance. Includes the costs, and no safety claim.
4. [Accidental Architecture](accidental-architecture.md) — how that serving-layer position was found. Not designed: discovered by someone reading inference-server code to quantize a model and recognizing that the place the server assembles its prompt is where a contract has to enter. The cache constraint was in a code comment rather than a design document, which is evidence about where the knowledge came from.

*Short version of the series:* a procedure performs the check. It cannot perform the judgement about which check matters.
