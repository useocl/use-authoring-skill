# Finding rules that are true for the wrong reason

For every invariant and contract, in this order:
1. Find each `forAll`, `implies`, `->notEmpty()`-guarded or `oclIsUndefined()`-guarded part.
2. For each, ask: is it true when the collection is empty? when the premise is false? when a navigation is undefined?
3. Write a probe scenario that makes it so (empty set, premise false, missing link) and run `check`. If the check is clean and the state is clearly wrong, the rule is vacuous there.
4. Fix direction: add a non-emptiness requirement, a rule for the case the premise leaves out, or a second rule for the other direction.
5. Keep the probe as a regression scenario, and label the finding.

Not vacuous but easy to confuse: an undefined attribute makes USE report the invariant as violated. A rule that works in one direction only (a reason is required for lateness, but a reason without lateness is allowed) is weak, not vacuous.

Worked pattern: in a booking model, `forAll` over the (possibly empty) task set and `implies` with a premise that is false after a cancelled state both pass silently; the probe is a scenario with an empty task set and one with a cancelled booking.
