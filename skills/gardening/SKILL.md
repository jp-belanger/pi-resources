---
name: gardening
description: Shortlist structural fixes, implement the chosen ones.
disable-model-invocation: true
---

# Gardening

Reduce complexity and improve clarity. When you finish, the code should read as if its final design had been there from the start.

## 0. You are the orchestrator

You run this task. Subagents do the meaningful work: auditing, designing, implementing, reviewing, and verifying. Keep your own context free for the big picture: the candidates, the user's choices, the trade-offs, and whether the result meets this skill's standards. Use judgement: do a step yourself when it is small enough that delegating would cost more context than it saves. Otherwise, read only what you need to check a subagent's claim. Point each subagent at this skill file and the sections that apply, and ask for compact answers rather than source or logs.

## 1. Discover broadly

- If the user named an area, stay within it. Otherwise, look at the repository structure, recent history, and the list of architecture or spec docs. These show the active seams and recent refactors.
- Split the scope into 2–4 natural slices, such as core libraries, services or UI, secondary languages, and cross-component contracts. Audit them in parallel with read-only subagents.
- Look for structural targets: places where a clean fix removes a whole class of drift, duplication, or weak representation across several components.
- Skip candidates that need product, deployment, or infrastructure decisions nobody asked you to make, such as retiring a live job or changing permissions or schemas on your own.
- Audit summaries tell you where to look, not what to propose. For each promising candidate, have a read-only subagent read its source and specs and design the fix under Section 2.

## 2. Design from first principles, not from audit findings

**The most common way gardening fails is retrofitting.** An audit lists symptoms and point fixes. If you propose or implement those fixes as written, you add wrapper types and layers to the existing design instead of simplifying it.

Design each candidate's fix before you shortlist it, and hold the chosen fix to the same standard during implementation. Check every design a subagent returns against this section, and send weak ones back. Ask two questions:

1. **Greenfield test:** *If we had known today's requirements on day one, how would we have designed this?*
2. **Retrospective test:** *Would someone designing this cleanly from scratch end up with this exact change?*

Watch for these signs of retrofitting:

- **A second type for an existing concept.** Don't add a near-duplicate next to an existing type, such as a restricted variant of a value type or a single-item form of a collection type. The exception is a split that clearly pays for itself across callers. If it takes a paragraph to explain how two similar types differ, drop one.
- **Breaking a shared interface without need.** Before you break a public API, check whether adding one focused method to the existing type would do the same job without changing any callers.
- **The same invariant enforced twice.** Don't wrap a value in a new type that enforces a guarantee an existing domain type already provides.
- **Leaky shared-library coupling.** Don't make unrelated callers import a generic utility from another domain's package just because both need it. Keep domain-specific wrappers inside their domain.
- **Single-caller lifts.** Don't move a type into a shared library if only one component uses it and no shared contract includes it.
- **Wrappers for a handful of call sites.** A new wrapper or adapter used in only 2–3 places usually adds more than it saves. Prefer direct methods on existing domain types.
- **Mixed idioms in one module.** When you move types into a module, give them and the module's existing types one consistent style for errors, serialization, and naming.
- **Unreachable defensive branches.** Don't replace a narrow decode of already-validated data with a broader dispatch whose error branch can only fire if a lower layer breaks its own contract.

## 3. Shortlist and let the user choose

Rank the candidates by leverage and present up to 5, best first, labeled **T1–T5**. Don't pad the list with weak candidates. For each one:

- **What:** the problem and the fix from Section 2, in one or two sentences, then one small sketch of the types and data flow. Use a `diff` of the type definitions or signatures that change, or a short before → after flow, such as `RawConfig → parse → Config → (re-validated in 3 services)` becoming `RawConfig → Config::load → Config`. Show only the types, fields, and steps that change, and name the files they live in.
- **Payoff:** what it removes or unifies, and roughly where.
- **Trade-offs:** cost, risk, or blast radius, such as touched components, compatibility concerns, or migration size.

Then stop and wait. Nobody writes code until the user picks. Implement only what they select. If they pick several, implement, review, and verify them as one change.

## 4. Make production code simpler, with no dead code

Delegate implementation, preferably to the subagent that designed the chosen fix. Keep this implementer alive until the work is accepted. Its context carries the change through review fixes and the user's feedback, so send those to it instead of briefing a new subagent.

Measure the diff honestly. Count **production lines** and **test lines** separately:

- **Production code should shrink or stay about the same size.** If a "simplification" adds a lot of production code, stop and find where the extra code came from.
- **The diff contains no unused code.** Check every added type, function, constructor, conversion, interface implementation, error variant, dependency, and export. Delete anything that no production code calls. Don't add helpers or conversions on speculation.
- **Finish the migration.** When you unify a duplicated type, predicate, or data shape, move every in-scope caller to it. Then delete every duplicate module and every dependency entry that is no longer used. Don't leave two ways to do the same thing, and don't leave orphaned files.

## 5. Test at the right behavioral seam, without redundant tests

The implementer compares every new or moved test with the existing suite before keeping it:

- **Don't duplicate fixture or golden tests.** If a fixture suite already covers invalid inputs, don't add unit tests for the same cases.
- **Don't keep an example test that a property test already covers.** Add any missing edge case to the property test and delete the example test.
- **Don't test the same validation at two layers.** Test rejection once, at the real boundary, such as config loading or decoding a stored record. Test the inner type separately only if it is a public contract of its own and has cases the boundary test doesn't reach.
- **Don't test private helpers.** Test observable behavior through the component's public interface.
- **Do test behavior that is actually new.** Examples include parity between layers (such as an in-memory predicate and its query-language equivalent), newly enforced config or contract constraints, and newly exposed serialization formats.

## 6. Review in two passes with subagents before finishing

This step is required. Don't report completion until both passes have run and you have dealt with their findings.

Use fresh, read-only subagents with separate mandates. Splitting the review keeps operational risk and code quality from competing for attention. Send accepted findings to the implementer to fix.

### Pass 1: Adversarial review

Look for correctness, contract, and operational risks:

- Stored data and backward compatibility. Could stricter decoding reject records that already exist in production?
- Byte-for-byte compatibility of wire formats, and shared fixtures across languages.
- Edge cases in new logic: empty inputs, duplicates, root and boundary cases, and ordering.
- Whether error messages are still useful to operators after the simplification.
- Whether specs match the code, plus leftover or untracked files and dependency or lockfile consistency.

### Pass 2: Code-quality review (after Pass 1 fixes)

Look **only** at complexity, readability, and more idiomatic implementations. Leave out deployment and operational concerns:

- Awkward round-trips, such as turning validated values back into raw strings and parsing them again instead of converting directly.
- Duplication that remains across the touched files.
- Clumsy formatting, unneeded exports, or overly complex conditions.

**Check Pass 2 suggestions against Section 2.** Accept only the ones that make the code simpler. Reject any that bring back abstractions you removed on purpose, such as speculative wrappers, duplicate domain types, or metaprogramming that hides searchable error messages.

## 7. State trade-offs and verify end to end

- **State trade-offs plainly.** Some simplifications have a real cost, such as stricter decoding of stored records or less specific error messages for config syntax. Explain each one briefly so the reviewer can decide, and call out any that the shortlist didn't predict.
- **Verify at the real boundary.** Have a subagent run formatters, strict lints with warnings treated as errors, unit and property tests, and integration tests against real dependencies, such as a real database. Run them after every substantial edit, not just once.
- **Update specs and docs in the same change** whenever contracted behavior changes.
- **Leave the work uncommitted for review** unless the user asks you to branch, commit, or open a pull request.
