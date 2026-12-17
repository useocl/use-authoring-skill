---
name: use-authoring
description: >
  Authors and validates UML/OCL models in USE (UML-based Specification Environment) with SOIL
  scenarios: classes, associations, invariants, pre/postconditions, abstraction and hierarchy,
  scenarios that run and that break rules on purpose, derived diagrams, and teaching material.
  Encodes the check-after-every-change loop, how to avoid vacuously true rules, where to put
  each rule, USE/SOIL/OCL pitfalls, and the questions that find gaps in a model. Activate when
  the user wants to create, review, extend, test or teach a USE model, write SOIL scenarios,
  diagnose a failing invariant or refusal, or judge whether a model's abstraction is right.
compatibility: >
  USE 7.5.0 and Java 21. Works best through useocl/use-tools (use_load_model, use_validate_soil,
  use_run_soil, use_check, use_eval, ...); without them, run `use -q model.use script.soil` and read USE's output.
metadata:
  author: jgsuess
  version: "1.0"
  license: CC-BY-4.0
allowed-tools: Read Write Bash(use:*)
---

# Authoring models in USE

USE is the checker: **trust its verdicts over your own reading of the model.** Everything below is about getting to a model whose rules you have actually seen both hold and fail.

## 1. The loop

1. **Describe** the domain in plain text: entities, rules, and the scenarios that must run (a normal case, cases where rules are broken or refused, a case with a knock-on effect). Say what you will leave out.
2. **Model** a small first version: classes, attributes, associations with multiplicities, operations with pre/postconditions, invariants.
3. **Populate** with SOIL: create objects, link them, call operations. Validate the script before running it (`use_validate_soil`, or read it once for syntax).
4. **Check** (`use_check`) after **every** change. Invariants are only evaluated when you ask (gotchas 3 and 4); a state can be wrong for many statements without a word from USE.
5. **Probe every invariant** before you trust it: for each rule write a scenario in which it fails, one in which it holds with its condition really applying, and one where its condition does not apply (an empty collection, a false premise) with a comment saying so; run `check -d` after each (one script may probe several rules, one object per case). A rule you never saw fail is untested (chapter 2).
6. **Read** the result: which invariant, which offenders. A refusal names the failed precondition; its values (often `null`) explain it.
7. **Revise** the model or the scenario, never the verdict.

## 2. A passing check proves little: break things on purpose

- Every invariant needs a **scenario in which it fails** and one in which it holds (verified: C10, C11). An invariant that never fails has only been shown to be untested (observed: 16 of 30 invariants in the airport run were never violated by the first five scenarios).
- **Vacuous truth** (verified: C1, C2, C4). `forAll` over an empty set is true; `p implies q` is true when `p` is false; adding `->notEmpty() and` makes the empty case violated. For each `forAll` and `implies` ask: what if the set is empty, what if the premise is false? Then write a probe scenario for each suspect. See `references/vacuity.md`.
- **Undefined values** (verified: C3). USE counts an invariant whose body is undefined for an instance as violated (a freshly created object with an unset attribute violates `self.n >= 0`, with the object as offender). Do not rely on that to detect missing data; state "is set" explicitly.
- **Mutation** (verified: C5). Change one attribute at a time and re-check: an invariant that no single change can break (for example a size limit on a link set) needs a structural scenario, or is redundant. Count preconditions that no scenario ever refuses.
- **Rules live twice, deliberately** (verified: C11): as preconditions (refuse at the call) and as invariants (detect after direct writes; a direct attribute write is accepted by USE and found only by `check`). Share the query that expresses the rule so it is stated once.

## 3. Where to put each rule

- **Abstraction earns its place by structure or behaviour.** Test for a subclass: does it add attributes, associations, operations or rules of its own? If it only changes values, make it an **enumeration or an attribute**; if no scenario ever instantiates it, **trim it** (observed: four size-class subclasses became one enum).
- A rule belongs on the class that **owns the concept** (information expert). If the same rule is written twice, lift it to a common superclass or a shared operation.
- **Keep access paths short** (Law of Demeter): `a.b.c.d` in a constraint is a smell; add a small query on the class that knows. Note the cost: helper operations raise the operation count (verified: C8; observed: operations roughly tripled during abstraction before trimming), so set size bounds as numbers.
- Watch for a **God class** (one class owning a third of all constraints); a state machine in one class may be cohesive rather than a God class, but say it is a judgement.
- **Pre/post balance.** Many preconditions and few postconditions means contracts describe what is allowed but not what happens. Add frame conditions for what must not change. USE has no `modifies`, so frame conditions are written out (verified: C7: `post m = m@pre` passes when `m` is untouched and refuses the call, rolling it back, when the operation changes `m`).
- **Whole-system conditions and construction.** Ask which rules concern the whole world (one operating day, unique identifiers) and **how instances come into being**: an owner object whose operation creates and plans them is better than raw `!new`.
- **Interval logic is reusable.** Time windows, bookings and rosters share one overlap rule on a common superclass; use half-open intervals (verified: C6: `[0,10)` and `[10,20)` are accepted, `[0,10)` and `[9,20)` are violated), and decide whether cancelled items still occupy resources.
- **Detect, then repair.** Where a change ripples (a delay), let invariants detect the inconsistency and give explicit repair operations, so a learner sees each effect. A derived, automatic formulation (recursion) works (verified: C9, a recursive derived attribute gave depths 0, 1, 2 on a three-node chain) and may still be the wrong teaching choice.

## 4. Data, size and complexity

- Use **real values with sources** where a number matters; flag weak ones; keep invented stand-ins labelled as such.
- Give size and teachability **numeric bounds up front** (classes, operations, invariants, lectures). An unnumbered bound is judged by feel.
- Measure complexity as **collection operations (`select`, `collect`, `forAll`, `exists`) and their nesting depth** (the measure agreed for the airport study), and keep scripts inside the budget of the tools (see `references/tools.md`).

## 5. Views

One **theme** per view, named in its title; at most nine nodes (7 plus or minus 2); a near-planar shape; abstraction and composition at the top; no decoration that carries no information (the class-diagram "(C)" circles were removed as clutter). Derive diagrams from real USE state (`use_render_view`); do not draw by hand.

## 6. Working with a person

- Take **intent, not solution**, but expect a person to give both; record which was which.
- **Ask questions of the model.** In the observed run, questions found more gaps than instructions did. See `references/questions.md` for the ones that paid off.
- When a person states a principle (layout, responsibility, size), apply it across the model and **report the measured effect** (before and after), not an opinion.
- Say what you left out and what you could not decide.

## 7. Teaching material

A good guide follows the loop above: why model first; USE as one kind of model; describe, model, populate, check, read, revise; abstraction and how to test it with many instances; vacuous truth with a worked example; a rule that was missed and a second way to say it; what testing can and cannot show; exercises. Provide a glossary with a source column; mark translations as the author's. For exercises, plant flaws in a **student variant** and keep the **answer key** separate.

## 8. State machines

USE 7.5.0 has protocol state machines (`psm`): they say which operations are allowed when, not what they do. The loop of chapter 1 applies unchanged, with these additions (details and a worked example in `references/statemachines.md`):

- **Every `psm` needs exactly one `create` transition** from the initial state; without it `oclIsInState` throws a NullPointerException inside USE (verified: SM-k).
- **Refuse on purpose:** from each state call an operation that is not allowed and check that it is refused and the state is unchanged (verified: SM-b). A machine whose illegal calls were never tried is untested.
- **`check` ignores state invariants** (verified: SM-f). State invariants only guard transitions (SM-e); a rule that must always hold needs an ordinary invariant too, for example `oclIsInState(airborne) implies pax > 0`, which is vacuous for every other state (SM-g): probe it.
- Triggers are written `op()` with empty parentheses; a class may have several `psm` blocks, each with its own `end`; no `sm`, no nested states (SM-i, SM-l, SM-h, SM-m).

## Not covered in this version

Association classes, the ASSL generator and test-suite languages, the Kodkod model validator plugin, and refactoring a large existing model. 
## References

- `references/gotchas.md`: verified USE, SOIL and OCL pitfalls.
- `references/vacuity.md`: finding rules that are true for the wrong reason.
- `references/questions.md`: questions that find gaps.
- `references/statemachines.md`: protocol state machines, verified rules, worked example.
- `references/tools.md`: the use-mcp tools, budgets, and fallbacks.
